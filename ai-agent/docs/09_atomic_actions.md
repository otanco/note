# レッスン 09  -  アトミックなステップと安全な実行

## どのような問いに答えるのか？

**「計画を安全かつ予測可能にするにはどうすればよいか？」**

「記事を書く」といった計画ステップは曖昧で、検証が困難である。アトミックなアクションは、ステップを、検証可能かつ安全に実行できる、可能な限り最小で明確に定義された操作へと分解する。

## 作成するもの

以下のようなアトミックなアクションシステム：
- 曖昧な計画ステップを、具体的で型付きのアクションに変換する
- 実行前にアクションを検証する
- スキーマを用いてパラメータの正確性を確保する
- 実行を予測可能かつデバッグ可能にする

## 新たに導入される概念

### 1. アトミック性

**アトミック性**とは、アクションを可能な限り最小の単位に分解することを指す。「記事を書く」ではなく、トピックや長さといった具体的なパラメータを指定した「generate_text」を用いる。

アトミックなアクションは分割不能であり、完全に成功するか完全に失敗するかのいずれかで、部分的な状態は存在しない。

### 2. 決定性

**決定性**とは、結果が予測可能であることを意味する。同一のアトミックアクションに同一の入力を与えた場合、（LLMのランダム性を考慮した上で）同様の結果が得られるはずである。

アトミックなアクションは、曖昧さを排除することで実行を決定論的なものにする。

### 3. 型付き実行

**型付き実行**とは、アクションに検証済みのスキーマが定義されていることを指す。各アクションでは以下を指定する：
- アクション名（例：「generate_text」）
- 必須入力（例：{"topic": string, "length": string}）
- 検証ルール

これにより、実行前にエラーを検出できる。

## （現時点では）行っていないこと

- アクション間の依存関係処理なし（[レッスン10](10_atom_of_thought.md)）
- 並列実行なし
- アクション実行の実装なし ― 変換と検証のみ

## コード

`agent/planner.py` を参照し、`create_atomic_action()` 関数を確認してください：

```python
def create_atomic_action(llm: LocalLLM, step: str) -> dict | None:
    """
    Convert a plan step into an atomic action.
    
    Used in: Lesson 09
    
    Args:
        llm: The language model to use
        step: A step from a plan
        
    Returns:
        Atomic action as a dictionary, or None if generation failed
    """
    from shared.utils import extract_json_from_text
    
    prompt = f"""Convert this step into an atomic action. Respond with ONLY valid JSON.

CRITICAL INSTRUCTIONS:
1. Respond with ONLY valid JSON
2. No explanations, no markdown, no other text
3. Start your response with {{ and end with }}

Required JSON format:
{{
  "action": "action_name",
  "inputs": {{"key": "value"}}
}}

The action should be a simple, atomic operation name.
The inputs should be a dictionary with the parameters needed for this action.

Step to convert:
{step}

Response (JSON only):"""
    
    for attempt in range(3):
        response = llm.generate(prompt, temperature=0.0)
        action = extract_json_from_text(response)
        
        if action and "action" in action:
            return action
    
    return None
```

また、`agent/agent.py` では：

```python
def create_atomic_action(self, step: str) -> dict | None:
    """
    Convert a plan step into an atomic action.
    
    Lesson 09 version.
    
    Args:
        step: A step from a plan (e.g., "Write an explanation of AI agents")
        
    Returns:
        Atomic action dictionary with "action" and "inputs", or None if generation failed
    """
    return create_atomic_action(self.llm, step)
```

注意点：
- **ステップの変換** - 曖昧なステップを、パラメータ付きの具体的なアクションに変換する
- **スキーマ検証** - アクションには「action」と「inputs」フィールドが必須
- **構造化出力** - 前回までのレッスンと同じJSONパターンを使用する
- **リトライロジック** - 有効なアトミックアクションを取得するために複数回試行する

## 実行方法

`complete_example.py` を参照し、`lesson_09_atomic_actions()` メソッドを確認してください：

```python
from agent.agent import Agent

agent = Agent("models/llama-3-8b-instruct.gguf")

# Convert a plan step into an atomic action
step = "Write an explanation of AI agents"
atomic_action = agent.create_atomic_action(step)
print(f"Step: {step}")
print(f"Atomic action: {atomic_action}")

# Example with a step from a plan
plan = agent.create_plan("Create a tutorial about Python")
if plan and "steps" in plan and plan["steps"]:
    first_step = plan["steps"][0]
    atomic_action_from_plan = agent.create_atomic_action(first_step)
    print(f"\nPlan step: {first_step}")
    print(f"Atomic action from plan step: {atomic_action_from_plan}")
```

## レッスン08と比較する

**レッスン08（計画）：**

```
Goal -> Plan: ["Research topic", "Create outline", "Write draft"]
```

計画とは、曖昧なステップの記述を並べたものである。

**レッスン09（アトミックアクション）：**

```
Step: "Write draft" -> Atomic: {"action": "generate_text", "inputs": {"topic": "...", "length": "..."}}
```

ステップは、検証済みのパラメータを持つ、具体的で型指定されたアクションとなる。

## 重要なポイント

### 小さなステップ＝安全なシステム

アクションが小さければ小さいほど、システムは安全になる。アトミックアクションとは：
- 検証が容易 － 実行前にパラメータを確認できる
- テストが容易 － 各アクションを独立してテストできる
- デバッグが容易 － 失敗が特定のアクションに限定される
- 致命的な失敗が起きにくい － 小さなアクションは影響範囲が限定的である

### 曖昧 vs 具体的

「記事を書く」は曖昧だ。「generate_text(topic='AI agents', length='1000 words')」は具体的だ。具体性があることで、検証と予測可能な実行が可能になる。

### 検証は早期に行われる

実行前にアクションを検証することで、エラーを早期に検知できる。無効なアクションを含む計画は、作業に着手する前に却下できる。

### 構成要素

アトミックアクションは構成要素である。複雑なワークフローは、それぞれが検証済みで安全な、多くのシンプルなアトミックアクションから構築される。

## よくある問題

**「アトミックアクションはまだ曖昧だ」**
- プロンプトでより明確な指示を出す
- 適切なアトミックアクションの例を提示する
- アクション名を事前定義されたセットに制限することを検討する

**「検証に失敗する」**
- アクションに「action」と「inputs」の両方のフィールドがあるか確認する
- JSON構造が正しいか検証する
- 入力に対するスキーマ検証の追加を検討する

**「変換に失敗する」**
- 一部のステップがアトミックアクションにきれいに対応しない場合がある
- 複数回のリトライを検討する（既に実装済み）
- どのようなアクションが適切なアトミックアクションとなるか、より詳細なコンテキストを提供する

## 演習

1. 異なる種類の計画ステップをアトミックアクションに変換する
2. 類似したステップのアトミックアクションを比較する
3. 実行前にアトミックアクションの検証を試みる
4. さまざまな入力パラメータ構造を試す

## 次は何？

[レッスン10](10_atom_of_thought.md)では、計画、アトミックアクション、および**依存関係**を組み合わせて、アクションを正しい順序で、さらには並列に実行できる実行グラフを作成する。

---

**重要なポイント：** 小さなステップ ＝ 安全なシステム。アトミックアクションは、曖昧な計画を具体的で検証済みの操作に分解することで、実行の予測可能性を高め、デバッグを容易にし、安全性を確保する。