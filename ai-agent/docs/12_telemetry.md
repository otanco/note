# レッスン 12 - テレメトリ（ランタイムの観測性）

## どのような問いに答えるのか？

**「実行時、私のエージェントは実際に何をしているのか？」**

評価によって、デプロイ前にエージェントが正常に動作するかが分かる。テレメトリによって、デプロイ中に何が起きているかが分かる。テレメトリがなければ、デバッグは当てずっぽうになる。

## 作成するもの

以下の機能を備えたテレメトリシステム：
- すべてのLLM呼び出しを入力・出力とともにログに記録する
- ツール呼び出しの成功率・失敗率を追跡する
- レイテンシとリトライ回数を測定する
- トレースによる事後デバッグを可能にする

## 新たに導入される概念

### 1. 構造化ロギング

**構造化ロギング**とは、print文ではなくJSONログを用いることを指す。各ログエントリは、タイムスタンプ、イベントタイプ、データ、エラーという一貫したスキーマを持つ。

```json
{"event_type": "llm_call", "timestamp": "2024-01-15T10:30:00", "duration_ms": 1523, "success": true}
```

これは検索可能で、解析可能、かつ機械可読である。

### 2. スパンとトレース

**スパン**とは、1つの操作――単一のLLM呼び出し、1回のツール実行、1回のメモリアクセス――のことである。

**トレース**とは、エージェントによる一連のやり取り――トレースIDによって紐付けられた複数のスパン――のことである。

何らかの不具合が発生した際、トレースを確認すれば、何が起きたのかをステップごとに正確に把握できる。

### 3. メトリクス

**メトリクス**とは、集計された数値のことである：
- `llm_success_rate` - JSONが正しくパースされる頻度は？
- `avg_latency_ms` - LLM呼び出しに要する時間は？
- `tool_failure_rate` - ツール呼び出しが失敗する頻度は？

メトリクスを使えば、エージェントの健全性を一目で把握できる。

## （今のところ）行っていないこと

- 分散トレーシングなし（単一マシンのみ）
- 本番環境用ダッシュボードなし（ファイルベースのロギング）
- アラート機能なし（手動確認）
- OpenTelemetryなし（シンプルさを重視）

## コード

`agent/telemetry.py` を参照：

```python
import json
import time
from datetime import datetime
from uuid import uuid4
from dataclasses import dataclass, asdict
from typing import Optional


@dataclass
class Span:
    """A single operation in a trace."""
    span_id: str
    trace_id: str
    event_type: str
    timestamp: str
    duration_ms: Optional[float] = None
    data: Optional[dict] = None
    error: Optional[str] = None


@dataclass
class Metrics:
    """Aggregated metrics for the agent."""
    llm_calls: int = 0
    llm_failures: int = 0
    llm_retries: int = 0
    tool_calls: int = 0
    tool_failures: int = 0
    total_latency_ms: float = 0.0
    
    @property
    def avg_latency_ms(self) -> float:
        return self.total_latency_ms / self.llm_calls if self.llm_calls > 0 else 0.0
    
    @property
    def llm_success_rate(self) -> float:
        return 1 - (self.llm_failures / self.llm_calls) if self.llm_calls > 0 else 0.0


class Telemetry:
    """Simple telemetry for agent observability."""
    
    def __init__(self, log_file: str = "agent_telemetry.jsonl"):
        self.log_file = log_file
        self.current_trace_id = None
        self.metrics = Metrics()
    
    def start_trace(self) -> str:
        """Start a new trace (one full agent interaction)."""
        self.current_trace_id = str(uuid4())[:8]
        return self.current_trace_id
    
    def log_llm_call(self, prompt_length: int, response_length: int, 
                     duration_ms: float, success: bool = True, error: str = None):
        """Log an LLM call."""
        span = Span(
            span_id=str(uuid4())[:8],
            trace_id=self.current_trace_id or "no-trace",
            event_type="llm_call",
            timestamp=datetime.now().isoformat(),
            duration_ms=round(duration_ms, 2),
            data={"prompt_length": prompt_length, "response_length": response_length},
            error=error
        )
        
        # Write to log file
        with open(self.log_file, "a") as f:
            f.write(json.dumps(asdict(span)) + "\n")
        
        # Update metrics
        self.metrics.llm_calls += 1
        self.metrics.total_latency_ms += duration_ms
        if not success:
            self.metrics.llm_failures += 1
```

注目点：
- **Dataclasses** - クリーンで型付きの構造体
- **JSONL形式** - 1行に1つのJSONオブジェクト、パースが容易
- **メトリクスの蓄積** - 集計値を逐次記録
- **トレースの紐付け** - すべてのスパンがトレースIDを共有

## 実行方法

`complete_example.py` を参照し、`lesson_12_telemetry()` メソッドを確認してください：

```python
from agent.agent import Agent
from agent.telemetry import Telemetry

agent = Agent("models/llama-3-8b-instruct.gguf")
telemetry = Telemetry()

# Start a trace
trace_id = telemetry.start_trace()
print(f"Trace ID: {trace_id}")

# Simulate some operations (in real usage, these come from instrumented agent)
import time

start = time.time()
result = agent.generate_structured("What is Python?", '{"answer": string}')
duration = (time.time() - start) * 1000

telemetry.log_llm_call(
    prompt_length=100,
    response_length=len(str(result)),
    duration_ms=duration,
    success=result is not None
)

# Check metrics
telemetry.print_summary()
```

出力例：

```
========================================
TELEMETRY SUMMARY
========================================
LLM Calls:      3
  Success Rate: 100.00%
  Avg Latency:  1245ms
  Retries:      0
Tool Calls:     2
  Success Rate: 100.00%
Memory Ops:     1
========================================
```

## ログファイルの確認

テレメトリは `agent_telemetry.jsonl` に記録される：

```jsonl
{"span_id": "a1b2c3d4", "trace_id": "x9y8z7w6", "event_type": "llm_call", "timestamp": "2024-01-15T10:30:00.123456", "duration_ms": 1523.45, "data": {"prompt_length": 256, "response_length": 89, "success": true}}
{"span_id": "e5f6g7h8", "trace_id": "x9y8z7w6", "event_type": "tool_call", "timestamp": "2024-01-15T10:30:02.456789", "duration_ms": 5.23, "data": {"tool": "calculator", "arguments": {"a": 42, "b": 7, "operation": "multiply"}}}
```

特定のインタラクションをデバッグするには、trace_id でフィルタリングする：

```bash
grep "x9y8z7w6" agent_telemetry.jsonl
```

## ログに記録する内容

| イベント | 収集するデータ | 理由 |
|-------|-----------------|-----|
| LLM呼び出し | prompt_length, response_length, duration_ms, success | レイテンシを追跡し、低速または失敗した呼び出しを特定する |
| ツールリクエスト | tool_name, arguments | 誤ったツール選択をデバッグする |
| ツール実行 | tool_name, result, error | ツールの失敗をデバッグする |
| 記憶操作 | operation, data | 保存・取得される内容を追跡する |
| 意思決定 | choices, selected | ルーティングの問題をデバッグする |

## レッスン11と比較する

**レッスン11（評価）：**
- デプロイ前に実行
- 既知の入力、期待される出力
- 二値の合否判定
- リグレッションを検出

**レッスン12（テレメトリ）：**
- デプロイ時に実行
- 未知の入力、観測された出力
- 継続的なモニタリング
- デバッグを可能にする

これらは相互に補完し合う関係にある。評価は不適切なコードのリリースを防ぐ。テレメトリは、リリース済みのコードがどのような動作をしているかを把握するのに役立つ。

## 重要なポイント

### テレメトリは単なる構造化ロギングである

魔法などない。単にJSONをファイルに書き出しているだけだ。その強みは以下にある：
- 一貫したスキーマ
- 関連イベントを紐付けるトレースID
- 集計されたメトリクス

### トレースはデバッグの最強の武器だ

ユーザーから「エージェントが変な回答をした」と報告があった場合、以下のように対応する：
1. トレースIDを取得する
2. そのトレースの全スパンを特定する
3. 何が起きたのかを正確に確認する

トレースがなければ、勘に頼ることになる。

### メトリクスでシステムの健全性がわかる

メトリクスを一目見て、異常がないか確認する：
- 成功率が低下している？プロンプトの問題を確認する
- レイテンシが増加している？モデルやハードウェアを確認する
- リトライが増えている？JSONパースを確認する

### まずはシンプルに。機能は後から追加しよう。

この実装ではファイルにログを出力する。まずはこれで十分だ。後々、以下のような機能を追加してもよい：
- データベースストレージ
- リアルタイムダッシュボード
- 閾値に基づくアラート通知

まずはファイルから始めよう。

## よくある問題

**「ログファイルが大きすぎる」**
- ログをローテーションする（1日/1時間ごとに新規ファイルを作成）
- 本番環境では失敗時のみログを記録する
- 長いデータフィールドを切り捨てる

**「必要なトレースが見つからない」**
- ユーザー向けエラーにトレースIDを追加する
- アプリケーションログにトレースIDを記録する
- トレースにユーザーIDを追加することを検討する

**「テレメトリのせいでエージェントの動作が遅くなっている」**
- 非同期にログを記録する（バッファリングしてから書き込む）
- 1スパンあたりに取得するデータ量を削減する
- すべてをログに記録するのではなく、サンプリングする

## 演習

1. エージェントのループにテレメトリを追加し、複数ステップにわたるやり取り全体をトレースする
2. 20回の構造化出力呼び出しにおけるJSONパース成功率を算出する
3. プロンプトの長さによるレイテンシを比較する
4. ログから失敗しているスパンを特定し、何が原因で問題が発生したかをデバッグする

## 次は何？

おめでとうございます！コアカリキュラムを修了しました。

これで、以下の機能を備えたエージェントが完成しました：
- 構造化出力（レッスン 03）
- 意思決定（レッスン 04）
- ツール呼び出し（レッスン 05）
- エージェントループ（レッスン 06）
- 記憶（レッスン 07）
- 計画（レッスン 08）
- アトミックアクション（レッスン 09）
- 依存関係グラフ（レッスン 10）
- 回帰テスト（レッスン 11）
- 実行時のオブザーバビリティ（レッスン 12）

これは、第一原理から構築された、完全で観測可能かつテスト可能なエージェントである。

---

**重要なポイント：** テレメトリ ＝ 構造化ロギング ＋ トレース ＋ メトリクス。「何かがおかしい」を「具体的に何が起きたのか」へと変える。
