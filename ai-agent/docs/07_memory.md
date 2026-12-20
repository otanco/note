# レッスン 07  -  記憶（短期・長期）

## どのような問いに答えるのか？

**「エージェントはどうやって物事を記憶するのか？」**

エージェントは、複数回のやり取りにわたって情報を記憶しておく必要がある。記憶がなければ、毎回ゼロから会話を始めることになる。記憶があることで、エージェントは過去の会話を積み重ね、コンテキストを維持できる。

## 作成するもの

以下のようなメモリシステム：
- やり取りをまたいで事実を保存する
- 必要に応じて関連する記憶を呼び出す
- メモリをエージェントのコンテキストに統合する
- 明示的なメモリ管理を可能にする

## 新たに導入される概念

### 1. コンテキスト vs メモリ

**コンテキスト**とは、現在のプロンプトに含まれるもの――モデルが今この瞬間に確認できるすべての情報のことである。**メモリ**とは、やり取りをまたいで保持される永続的なストレージのことである。

コンテキストは一時的なものである。メモリは永続的である。必要に応じて、メモリがコンテキストに読み込まれる。

### 2. 永続性

**永続性**とは、ターンをまたいで事実を保存することを指す。ユーザーが「私の名前はアリスです」と言った際、その事実は保存され、今後のやり取りでも利用可能であるべきである。

永続性がなければ、エージェントはやり取りのたびにすべてを忘れてしまう。

### 3. 検索

**検索**とは、必要に応じて関連する記憶を呼び出すことである。ユーザーが「私の名前は何？」と尋ねた際、エージェントは記憶から「ユーザーの名前はアリスです」を取り出し、それを用いて回答する。

単純な検索とは、「すべての記憶を取得する」ことを意味する場合がある。より高度な検索では、現在のクエリに基づいて関連する記憶を探し出す。

## （今のところ）行っていないこと

- 計画なし ([レッスン 08](08_planning.md))
- 高度な記憶検索なし ― 単なる「すべて取得」の検索
- 記憶の減衰や優先順位付けなし

## コード

`agent/agent.py` を参照し、`run_with_memory()` メソッドを確認してください：

```python
def run_with_memory(self, user_input: str) -> dict | None:
    """
    Run agent with memory context.
    
    Lesson 07 version.
    
    Args:
        user_input: User's input
        
    Returns:
        Response with potential memory update
    """
    memory_context = self.memory.get_all()
    
    # Build memory context string
    if memory_context:
        memory_str = "You remember the following:\n" + "\n".join(f"- {item}" for item in memory_context)
    else:
        memory_str = "You have no memories yet."
    
    prompt = f"""{self.system_prompt}

You are an agent with memory. You must respond with ONLY valid JSON.

{memory_str}

CRITICAL INSTRUCTIONS:
1. Respond with ONLY valid JSON
2. No explanations, no markdown, no other text
3. Start your response with {{ and end with }}
4. If the user tells you information (like their name), save it to memory
5. If the user asks about something you remember, USE YOUR MEMORY to answer

Required JSON format:
{{"reply": "your response text", "save_to_memory": "fact to remember" or null}}

Examples:
- User says "My name is Alice" -> {{"reply": "Nice to meet you, Alice!", "save_to_memory": "User's name is Alice"}}
- User asks "What's my name?" and you remember "User's name is Alice" -> {{"reply": "Your name is Alice", "save_to_memory": null}}

User input: {user_input}

Response (JSON only):"""
    
    for attempt in range(3):
        response = self.llm.generate(prompt, temperature=0.0)
        parsed = extract_json_from_text(response)
        
        if parsed and "reply" in parsed:
            # Save to memory if requested
            if parsed.get("save_to_memory"):
                self.memory.add(parsed["save_to_memory"])
            
            self.state.increment_step()
            return parsed
    
    return None
```

注意点：
- **記憶の検索** - `memory.get_all()` は保存済みのすべての記憶を読み込む
- **コンテキストへの統合** - 記憶はプロンプトに含まれる
- **明示的な保存** - エージェントはJSON経由で保存内容を明示的に指定する
- **自動永続化** - `save_to_memory` が指定されると、自動的に保存される

## 実行方法

`complete_example.py` を参照し、`lesson_07_memory()` メソッドを確認してください：

```python
from agent.agent import Agent

agent = Agent("models/llama-3-8b-instruct.gguf")

# First interaction - store name
response1 = agent.run_with_memory("My name is Alice")
if response1 and "reply" in response1:
    print(f"Response 1: {response1['reply']}")

# Second interaction - recall name
response2 = agent.run_with_memory("What's my name?")
if response2 and "reply" in response2:
    print(f"Response 2: {response2['reply']}")

print(f"Memory contents: {agent.memory.get_all()}")
```

![記憶システム](../diagrams/lesson-07-memory.png)

## レッスン06と比較する

**レッスン06（エージェントループ）：**

```
Loop -> Step 1 -> Step 2 -> Step 3 -> Done
         |         |        |
       Action   Action   Action
```

状態はループ内で保持されるが、ループ終了時にリセットされる。

**レッスン07（記憶）：**

```
Interaction 1 -> Save "name is Alice" -> Memory stores it
Interaction 2 -> Load memory -> "Your name is Alice"
```

記憶は完全に独立したやり取りをまたいで保持される。

## 重要なポイント

### 記憶は明示的な保存である

記憶は**明示的な保存**であり、意識ではない。それは参照・変更・削除が可能なデータである。隠れた推論はなく、単に事実が保存されているだけだ。

### シンプルこそ強力だ

この記憶システムはシンプルだ。文字列を保存し、それらすべてを取得する。それでいて、驚くほど有用だ。より高度な検索は後から導入できるが、この基盤があれば十分だ。

### エージェントがストレージを制御する

エージェントは `save_to_memory` フィールドを通じて、何を保存するかを決定する。これを自動化することも可能だが、明示的に制御することで予測可能性を維持できる。

### コンテキストの読み込み

記憶はプロンプトのコンテキストに読み込まれる。モデルは記憶に直接アクセスすることはできず、プロンプトに含めた内容のみを参照する。

## よくある問題

**「エージェントが情報を保存しない」**
- レスポンスに `save_to_memory` が含まれているか確認する。
- memory.add() が呼び出されているか確認する。
- プロンプトで、いつ保存すべきかが明確に説明されているか確認する。

**「エージェントが内容を忘れる」**
- プロンプトに記憶が読み込まれているか確認する。
- 呼び出しをまたいで記憶が保持されているか確認する。
- 記憶のコンテキスト文字列が含まれているか確認する。

**「記憶が肥大化しすぎる」**
- このシンプルなシステムは、すべての記憶を永続的に保存する。
- 記憶の上限設定や削除を検討する。
- より高度なシステムでは、記憶の優先順位付けや要約が可能である。

## 演習

1. 複数の事実を保存し、それらがどのように蓄積されるかを確認する。
2. 記憶にない内容について質問してみる。
3. `agent.memory.get_all()` を手動で確認し、保存されているデータを見る。
4. 記憶の形式を変更し、挙動にどのような影響が出るかを確認する。

## 次は何？

[レッスン 08](08_planning.md)では、**計画**――複雑な目標を一連のステップに分解する機能――を追加する。

---

**重要なポイント：** 記憶＝データの保存であり、思考ではない。明示的で検証可能であり、エージェントにやり取りをまたいだ継続性をもたらす。