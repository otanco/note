# レッスン 11 - 評価（エージェントの回帰テスト）

## どのような問いに答えるのか？

**「何かを変更した後、エージェントがまだ動作しているかどうかはどうやって確認すればいいのか？」**

ツール、記憶、構造化出力が揃うと、プロンプトの変更にはリスクが伴う。わずかな文言の変更でJSONのパースが失敗することがある。「改善」によって、ツール呼び出しの信頼性が低下することもある。評価がなければ、品質は静かに低下していく。

評価スイートとは、エージェントを実行し、不具合が発生しなかったことを検証する単なるPythonファイルのことだ。

## 作成するもの

以下の機能を備えた評価システム：
- プロンプトとJSONパースの信頼性をテストする
- ツール呼び出しの正確性を検証する
- 記憶の保存と想起サイクルを確認する
- デプロイ前にリグレッションを検出する

## 新たに導入される概念

### 1. 評価スイート

**評価スイート**とは、エージェントの挙動を検証するためのテストケースの集合である。各ケースには入力と期待される結果が設定されている。プロンプトを変更するたびに、このスイートを実行する。

これは魔法ではない。単に既知の入力でエージェントを実行し、出力を確認するだけだ。

### 2. ゴールデンデータセット

**ゴールデンデータセット**とは正準な情報源であり、常にパスしなければならない既知の正常な例である。ゴールデンケースが失敗した場合、エージェントに不具合がある（テストの問題ではない）。

ゴールデンデータセットは、プロンプトと併せてバージョン管理される。プロンプトを変更した際は、ゴールデンデータセットを実行して、不具合が発生していないかを確認する。

### 3. ハードアサーション vs ソフトアサーション

**ハードアサーション**は常にパスしなければならない：
- JSONが有効であること
- 必須フィールドが存在すること
- ツール名が利用可能なツールと一致すること

**ソフトアサーション**は通常パスすべきである：
- 回答が意味的に正しいこと
- 表現が適切であること
- ツールの引数が最適であること

まずはハードアサーションから始める。ソフトアサーションは後から追加する。

## 実環境で失敗する理由

表現を改善するためのプロンプト変更は、以下のような影響を及ぼす可能性がある：
- 冗長性の増加
- JSONがコンテキストウィンドウからはみ出す
- パースの失敗
- ...正しさは変えずに。

だからこそ評価が存在する。こうしたサイレントな失敗を検出するためだ。

## （今のところ）やっていないこと

- 実行時のモニタリングなし（[レッスン12](12_telemetry.md)）
- A/Bテストなし
- 本番環境のオブザーバビリティなし
- LLM-as-judgeによる評価なし（現時点では複雑すぎる）

## コード

`agent/evals.py` を見てみよう：

```python
from dataclasses import dataclass, field
from typing import Any


@dataclass
class EvalResult:
    """Result of a single eval case."""
    passed: bool
    input: str
    expected: Any = None
    actual: Any = None
    error: str | None = None


@dataclass 
class EvalSuiteResult:
    """Result of running an eval suite."""
    name: str
    passed: int = 0
    failed: int = 0
    results: list[EvalResult] = field(default_factory=list)
    
    @property
    def pass_rate(self) -> float:
        return self.passed / (self.passed + self.failed) if (self.passed + self.failed) > 0 else 0.0
    
    def summary(self) -> str:
        status = "✓ PASSED" if self.failed == 0 else "✗ FAILED"
        return f"{self.name}: {status} ({self.passed}/{self.passed + self.failed})"


class AgentEval:
    """Regression testing for agent capabilities."""
    
    def __init__(self, agent):
        self.agent = agent
    
    def test_structured_output(self, cases: list[dict]) -> EvalSuiteResult:
        """Test that structured output parses correctly and matches schema."""
        suite = EvalSuiteResult(name="Structured Output")
        
        for case in cases:
            result = self.agent.generate_structured(case["input"], case["schema"])
            
            # Check 1: Did we get valid JSON?
            if result is None:
                suite.add_result(EvalResult(
                    passed=False,
                    input=case["input"],
                    error="Failed to parse JSON"
                ))
                continue
            
            # Check 2: Are required fields present?
            missing = [f for f in case.get("must_have_fields", []) if f not in result]
            if missing:
                suite.add_result(EvalResult(
                    passed=False,
                    input=case["input"],
                    error=f"Missing fields: {missing}"
                ))
                continue
            
            suite.add_result(EvalResult(passed=True, input=case["input"], actual=result))
        
        return suite
```

注目点：
- **プレーンなPython** - テストフレームワーク不要
- **構造化された結果** - 各結果に入力、期待値、実際の結果、エラーを記録
- **組み合わせ可能** - 1つのスイートでも、複数でも実行可能
- **アクション可能** - 失敗時に、何が問題だったのかが正確にわかる

## 黄金のデータセット

`evals/golden_datasets.py` を見てみよう：

```python
STRUCTURED_OUTPUT_GOLDEN = [
    {
        "input": "Explain quantum computing in one sentence",
        "schema": """{
  "topic": "the topic name as a string",
  "difficulty": "beginner" or "intermediate" or "advanced"
}

Example: {"topic": "machine learning", "difficulty": "intermediate"}""",
        "must_have_fields": ["topic", "difficulty"]
    },
]

TOOL_CALL_GOLDEN = [
    {
        "input": "What is 42 * 7?",
        "expected_tool": "calculator",
        "expected_args": {"operation": "multiply"}
    },
]

MEMORY_GOLDEN = [
    {
        "store_input": "My name is Alice",
        "query_input": "What's my name?",
        "expected_in_response": "Alice"
    },
]
```

注目点：
- **例付きの複数行スキーマ** - 1行のスキーマはモデルを混乱させやすい
- **バージョン管理済み** - リポジトリ内に保存されている
- **エッジケースを網羅** - 特殊文字、数値など
- **具体的なアサーション** - 「動作する」ではなく「このフィールドが存在する」

## 実行方法

`complete_example.py` を見て、`lesson_11_evals()` メソッドを確認しよう：

```python
from agent.agent import Agent
from agent.evals import AgentEval, print_eval_report
from evals.golden_datasets import (
    STRUCTURED_OUTPUT_GOLDEN,
    TOOL_CALL_GOLDEN,
    MEMORY_GOLDEN
)

agent = Agent("models/llama-3-8b-instruct.gguf")
evaluator = AgentEval(agent)

# Run all evals
results = evaluator.run_all(
    structured_cases=STRUCTURED_OUTPUT_GOLDEN,
    tool_cases=TOOL_CALL_GOLDEN,
    memory_cases=MEMORY_GOLDEN
)

# Print report
print_eval_report(results)
```

出力例：

```
==================================================
EVAL REPORT
==================================================

Structured Output: ✓ PASSED (4/4)
Tool Calls: ✓ PASSED (5/5)
Memory Cycle: ✓ PASSED (3/3)

--------------------------------------------------
Overall: ✓ ALL PASSED (12/12)
==================================================
```

あるいは、不具合が発生したとき：

```
==================================================
EVAL REPORT
==================================================

Structured Output: ✗ FAILED (3/4)
  ✗ Input: What does 'hello world' mean in progra...
    Expected: Fields: ['explanation']
    Actual: Missing: ['explanation']
    Error: Schema contract violated

--------------------------------------------------
Overall: ✗ 1 FAILED (11/12)
==================================================
```

## テスト対象

| コンポーネント | 評価対象 | アサーション例 |
| --------- | ------------ | ----------------- |
| 構造化出力 | JSONの妥当性 + スキーマ準拠 | `parse_json(output) is not None and matches schema` |
| 判定 | 正しいルーティング | `decision in valid_choices` |
| ツール呼び出し | 正しいツール + 引数 | `tool_call["tool"] == "calculator"` |
| 記憶 | 保存/取得サイクル | `agent.memory.get_all()` に保存済みの事実が含まれる |

## レッスン03と比較する

**レッスン03（構造化出力）：**
- 生成時の単発検証
- JSONエラー時のリトライ
- 履歴なし

**レッスン11（評価）：**
- 多数のケースにわたる体系的なテスト
- 経時的な成功率の追跡
- デプロイ前のリグレッション検出

## 重要なポイント

### 評価は単なるアサーションである

ここに魔法はない。エージェントを実行し、出力を確認し、合否を報告する。重要なのは、これを体系的に行うことだ。

### 黄金のデータセットこそが契約である

「エージェントは動作するか？」と聞かれたら、黄金のデータセットを提示する。合格率100%＝動作する。それ未満＝修正すべき具体的な不具合がある。

### 変更のたびに評価を実行する

ワークフロー：
1. プロンプトを変更する
2. 評価を実行する
3. 不合格があれば修正または元に戻す
4. コミットする

こうして品質の低下を防ぐ。

### まずはシンプルに

テストケースは1,000件も必要ない。まずは機能ごとに5〜10件の黄金ケースから始めよう。本番環境でエッジケースが見つかるたびに追加していく。

## よくある問題

**「評価が遅すぎる」**
- クイックチェックには小規模なサブセットを実行する
- コミット前に全スイートを実行する
- モデルのロードキャッシュを検討する

**「ソフトアサーションは不安定だ」**
- まずはハードアサーションのみから始める
- 十分なデータが揃ったらソフトアサーションを追加する
- セマンティックマッチの前に完全一致の使用を検討する

**「何をテストすればいいか分からない」**
- まずは正常系から始める
- 本番環境で失敗したケースを追加する
- エッジケース（空入力、特殊文字など）を網羅する

## 演習

1. 現在失敗している新しい黄金ケースを追加し、プロンプトを修正する
2. 意図的にプロンプトを壊し、評価でリグレッションが検出されるか検証する
3. エッジケース（空入力、非常に長い入力、Unicode）を追加する
4. 計画（レッスン08）用の黄金データセットを作成する

## 次は何？

[レッスン12](12_telemetry.md)では、**テレメトリ**を追加する。テスト時だけでなく、実行時にエージェントが何を行っているかを把握するためだ。

---

**重要なポイント：** 評価＝体系的なテスト。黄金データセット＝契約。プロンプトを変更するたびに実行すること。
