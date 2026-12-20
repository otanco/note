# レッスン 06  -  エージェントのループ

## どのような問いに答えるのか？

**「これがどうやってチャットボットではなくエージェントになるのか？」**

回答：状態を保持し、**観察・判断・行動・反復**ができる場合である。チャットボットは一度応答して終了する。エージェントは目標に向けて複数のステップを踏む。

## 作成するもの

以下の動作を行うエージェントループ：
- 複数のステップを順次実行する
- ステップ間で状態を保持する
- 現在の状態に基づいて行動を決定する
- 目標に到達するか、最大ステップ数を超えた時点で終了する

## 新たに導入される概念

### 1. エージェントループ

**エージェントループ**とは、「観察・判断・行動」を繰り返すサイクルのことである。各イテレーションにおいて、エージェントは現状を把握し、何をすべきかを判断し、その行動を実行し、完了するまでこれを繰り返す。

これがエージェントと単純なチャットボットを分ける点である。エージェントは一度の応答で止まることはない。

### 2. 状態遷移

**状態遷移**は、ステップごとにエージェントの状態がどのように変化するかを追跡する。状態には、ステップ数、完了状況、蓄積された結果、あるいはその他の追跡情報が含まれる場合がある。

状態により、ループは自身の進捗と履歴を把握できる。

### 3. 終了条件

**終了条件**は、ループがいつ停止するかを決定する。一般的な条件には以下のようなものがある：
- エージェントが「完了」と判断した場合
- 最大ステップ数に達した場合
- 目標が達成された場合
- エラーが発生した場合

終了条件がなければ、ループは永遠に回り続けることになる。

## （今のところ）行っていないこと

- ループ間の記憶なし ([レッスン 07](07_memory.md))
- 計画なし ([レッスン 08](08_planning.md))
- 高度な推論なし ― 単なる単純なステップごとの判断

## コード

`agent/agent.py` を確認し、`agent_step()` と `run_loop()` メソッドを見てほしい：

```python
def agent_step(self, user_input: str) -> dict | None:
    """
    Execute one step of the agent loop: observe, decide, act.
    
    Lesson 06 version.
    
    Args:
        user_input: User's input or system observation
        
    Returns:
        Action decision or None if step failed
    """
    state_dict = self.state.to_dict()
    
    prompt = f"""{self.system_prompt}

You are an agent. You must decide the next action and respond with ONLY valid JSON.

Current state: steps={state_dict.get('steps', 0)}, done={state_dict.get('done', False)}

Available actions: analyze, research, summarize, answer, done

CRITICAL INSTRUCTIONS:
1. Respond with ONLY valid JSON
2. No explanations, no markdown, no other text
3. Start your response with {{ and end with }}

Required JSON format:
{{"action": "action_name", "reason": "explanation"}}

User input: {user_input}

Response (JSON only):"""
    
    for attempt in range(3):
        response = self.llm.generate(prompt, temperature=0.0)
        parsed = extract_json_from_text(response)
        
        if parsed and "action" in parsed:
            if "reason" not in parsed:
                parsed["reason"] = f"Taking action: {parsed['action']}"
            self.state.increment_step()
            return parsed
    
    return None

def run_loop(self, user_input: str, max_steps: int = 5):
    """
    Run the agent loop for multiple steps.
    
    Args:
        user_input: Initial user input
        max_steps: Maximum number of steps to execute
        
    Returns:
        List of action results
    """
    self.state.reset()
    results = []
    
    while not self.state.done and self.state.steps < max_steps:
        action = self.agent_step(user_input)
        
        if action:
            results.append(action)
            
            # Simple termination condition
            if action.get("action") == "done":
                self.state.mark_done()
        else:
            break
    
    return results
```

注意点：
- **状態管理** - 各ステップでステップカウンタをインクリメントし、完了判定を行う
- **ループ構造** - `while not done` は終了まで継続する
- **アクションの蓄積** - 結果はステップをまたいで収集される
- **安全制限** - `max_steps` により無限ループを防ぐ

## 実行方法

`complete_example.py` を確認し、`lesson_06_agent_loop()` メソッドを見てほしい：

```python
from agent.agent import Agent

agent = Agent("models/llama-3-8b-instruct.gguf")

print("\nNote: Repetition in early iterations is expected.")
print("The agent refines its understanding step by step and may repeat analysis")
print("before converging on a clearer explanation.\n")

results = agent.run_loop("Help me understand loops", max_steps=3)

for i, result in enumerate(results, 1):
    print(f"Iteration {i}:")
    action = result.get("action", "unknown")
    reason = result.get("reason", "No reason provided")
    print(f"  Action: {action}")
    print(f"  Reason: {reason}")
    if i < len(results):
        print()
```

出力には、実行されたアクションとその理由を含む各イテレーションが表示される。初期のイテレーションでは繰り返しが発生することがある点に注意してほしい。エージェントはステップごとに理解を精緻化していく。

## レッスン05と比較する

**レッスン05（ツール呼び出し）：**

```
Request -> Tool call -> Result -> Done
```

単一のインタラクション：リクエスト、実行、返却。

**レッスン06（エージェントループ）：**

```
Input -> Step 1 -> Step 2 -> Step 3 -> Done
          |        |        |
        Action   Action   Action
```

一連の複数のステップで、それぞれが次に何をすべきかを決定する。

![エージェントループのフロー](../diagrams/lesson-06-agent-loop.png)

## 重要なポイント

### エージェントは巧妙なプロンプトではない

エージェントは巧妙なプロンプトではない。それは**状態を持つループ**だ。魔法はプロンプトにあるのではなく、観測、意思決定、行動という繰り返しのサイクルにある。

### 状態が継続性を可能にする

状態がなければ、各ステップは独立したものになる。状態があれば、ステップ同士が積み重なり、目標に向けた進捗を追跡できる。

### 終了は極めて重要である

常に終了条件を設けよう。これがないとループが無限に回り続けたり、リソースを不必要に消費したりする恐れがある。`max_steps`はシンプルながら不可欠な安全機構だ。

### シンプルこそが良い

このループは意図的にシンプルにしている。複雑な推論は後からでも可能だ。まずは行動を繰り返すというパターンを確立しよう。

## よくある問題

**「ループが無限に回り続ける」**
- 終了条件が適切に設定されているか確認する
- `max_steps` が確実に適用されているか検証する
- エージェントが「完了」を通知できるか確認する

**「各ステップが独立しているように見える」**
- プロンプトに状態情報を含める
- 蓄積された結果を後続のステップに渡す
- 意思決定プロセスから状態が見えるようにする

**「エージェントが進展しない」**
- アクションが実際に何らかの変化をもたらしているか確認する
- 状態が正しく更新されているか検証する
- エージェントが関連する状態情報を認識できているか確認する

## 演習

1. 利用可能なアクションを変更して、ループがどのように適応するかを確認する
2. `max_steps` を変更して、挙動への影響を観察する
3. ステップ数以外の状態変数を追加する
4. さまざまな終了条件を試す

## 次は何？

[レッスン 07](07_memory.md)では、エージェントが単一のループ内だけでなく、複数のやり取りにわたって情報を記憶できるよう、**記憶**機能を追加する。

---

**重要なポイント：** エージェント = ループ + 状態。それだけだ。ループが多段階の挙動を可能にし、状態が継続性を可能にする。