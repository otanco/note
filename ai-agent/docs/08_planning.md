# レッスン 08  -  データとしての計画（思考ではない）

## どのような問いに答えるのか？

**「エージェントはどうすれば複数ステップのタスクを解決できるか？」**

複雑なタスクには複数のステップが必要となる。計画とは、目標を段階的に実行可能な一連のアクションに分解することである。

## 作成するもの

以下のような計画システム：
- 目標から段階的な計画を生成する
- 計画と実行を分離する
- 計画をデータ構造として保存する
- 計画を順次実行する

## 新たに導入される概念

### 1. 計画 vs 実行

**計画**とは、目標を達成するために必要な手順を生成することである。**実行**とは、実際にそれらの手順を行うことである。これらを分離することで、以下が可能になる：
- 実行前に計画を精査する
- 必要に応じて計画を修正する
- 実行とは別に計画のデバッグを行う

この分離は非常に強力である。エージェントが実際に実行する前に、何をすべきかを「考えている」様子を確認できる。

### 2. 手順の順序付け

**手順の順序付け**は、アクションの順序を決定する。手順は互いに依存する場合（手順2には手順1の出力が必要）もあれば、独立している場合もある。

現時点では、手順を順番に実行する。今後のレッスンでは、依存関係をより明示的に扱う。

### 3. 検証

**検証**では、実行前に計画をチェックする。計画は有効なJSONか？必要な構造を備えているか？手順は妥当か？

計画を検証することで、実行に時間を費やす前にエラーを検出できる。

## （今のところ）行わないこと

- 依存関係の処理なし ([レッスン 10](10_atom_of_thought.md))
- アトミックアクションの検証なし ([レッスン 09](09_atomic_actions.md))
- 並列実行なし - 手順は逐次的に実行される

## コード

`agent/agent.py` を確認し、`create_plan()` と `execute_plan()` メソッドを見てほしい：

```python
def create_plan(self, goal: str) -> dict | None:
    """
    Generate a plan to achieve a goal.
    
    Lesson 08 version.
    
    Args:
        goal: The goal to achieve
        
    Returns:
        Plan with steps
    """
    plan = create_plan(self.llm, goal)
    
    if plan:
        self.state.current_plan = plan
    
    return plan

def execute_plan(self, plan: dict) -> list:
    """
    Execute a plan step by step.
    
    Args:
        plan: Plan dictionary with "steps" list
        
    Returns:
        List of execution results
    """
    if not plan or "steps" not in plan:
        return []
    
    results = []
    
    for step in plan["steps"]:
        # Simple execution - in reality you'd call tools, etc.
        result = {
            "step": step,
            "executed": True
        }
        results.append(result)
        self.state.increment_step()
    
    return results
```

そして、`agent/planner.py` のプランナー実装：

```python
def create_plan(llm: LocalLLM, goal: str) -> dict | None:
    """
    Generate a plan to achieve a goal.
    
    Used in: Lesson 08
    
    Args:
        llm: The language model to use
        goal: The goal to achieve
        
    Returns:
        Plan as a dictionary with a "steps" list, or None if generation failed
    """
    from shared.utils import extract_json_from_text
    
    prompt = f"""Create a step-by-step plan to achieve the goal. Respond with ONLY valid JSON.

CRITICAL INSTRUCTIONS:
1. Respond with ONLY valid JSON
2. No explanations, no markdown, no other text
3. Start your response with {{ and end with }}

Required JSON format:
{{"steps": ["step1", "step2", "step3"]}}

Goal: {goal}

Response (JSON only):"""
    
    for attempt in range(3):
        response = llm.generate(prompt, temperature=0.0)
        plan = extract_json_from_text(response)
        
        if plan and "steps" in plan and isinstance(plan["steps"], list):
            return plan
    
    return None
```

注意点：
- **構造化出力** - 計画はJSONデータ構造である
- **検証** - 計画が想定通りの構造であるかを確認する
- **リトライロジック** - 有効な計画を得るために複数回試行する
- **単純な実行** - 手順は順に実行される（実際の実行ロジックは後述）

## 実行方法

`complete_example.py` を確認し、`lesson_08_planning()` メソッドを見てほしい：

```python
from agent.agent import Agent

agent = Agent("models/llama-3-8b-instruct.gguf")

plan = agent.create_plan("Write a blog post about AI agents")
print(f"Plan: {plan}")

if plan:
    results = agent.execute_plan(plan)
    print(f"Execution results: {results}")
```

## レッスン07と比較する

**レッスン07（記憶）：**

```
User: "My name is Alice" -> Save to memory
User: "What's my name?" -> Retrieve from memory
```

事実を保存・取得する。

**レッスン08（計画）：**

```
Goal: "Write article" -> Plan: ["Research", "Outline", "Write", "Review"]
Plan -> Execute each step -> Results
```

一連の手順を生成・実行する。

![計画フロー](../diagrams/lesson-08-planning.png)

## 重要なポイント

### 計画は思考ではない

計画は思考ではなく、**データ構造**である。これにより、検査・修正が可能となり、安全性も確保される。実行前に、計画を確認・編集・検証することができる。

### 計画 = データ生成

計画とは高度な推論ではなく、構造化データの生成である。モデルは、他のあらゆる構造化出力を生成するのと同様に、手順のリストを生成する。

### 個別のフェーズ

計画と実行を分離することで、以下のことが可能になる：
- 実行せずに計画をデバッグする
- 実行前に計画を修正する
- 類似の目的に計画を再利用する
- 計画を独立してテストする

### シンプルな実行

現時点では、実行はシンプルだ。単に手順を順に辿ればよい。今後のレッスンでは、依存関係や検証を伴う、より高度な実行方法について解説する。

## よくある問題

**「計画が曖昧すぎる」**
- 目標をより具体的にする
- プロンプトに適切な計画の例を提示する
- 非常に大まかな目標を細分化することを検討する

**「手順の順序が間違っている」**
- モデルが順序を決定する － 必要に応じて検証する
- 依存関係の情報を追加することを検討する
- 必要に応じて、実行前に手順を確認し、順序を入れ替える

**「実行しても何も起きない」**
- このレッスンの実行部分はプレースホルダーである。
- 実際には、ツールやその他の関数を呼び出すことになる。
- 実装よりもパターンの方が重要である。

## 演習

1. 異なる種類の目標に対する計画を生成する
2. 実行前に計画を手動で修正する
3. 複数回の実行にわたり、同一目標に対する計画を比較する
4. 計画の網羅性を検証する

## 次は何？

[レッスン 09](09_atomic_actions.md)では、計画の手順を検証済みスキーマを持つ**アトミックアクション**に変換することで、実行の安全性を高める。

---

**重要なポイント：** 計画＝データ生成であり、推論ではない。計画とは、複数ステップの実行を可能にする、検証可能なデータ構造である。