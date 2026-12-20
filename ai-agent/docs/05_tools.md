# レッスン 05  -  ツールの導入

## どのような質問に答えるのか？

**「モデルに何かを頼めるだろうか？」**

ツールは、エージェントの機能をテキスト生成の枠を超えて拡張する。単にテキストを生成するだけでなく、エージェントは計算やAPI呼び出し、ファイル操作といったアクションをリクエストできる。

## 作成するもの

以下のようなツール呼び出しシステム：
- エージェントが構造化パラメータを用いて特定のツールをリクエストできるようにする
- 実行前にツールリクエストを検証する
- ツールリクエストとツール実行を分離する
- モデルを再学習させることなくエージェントの機能を拡張する

## 新たに導入される概念

### 1. ツールインターフェース

**ツールインターフェース**とは、エージェントがリクエストできる定義済みのAPIのことである。ツールには `calculator(a, b, operation)` のように、名称とパラメータがある。エージェントがツールをリクエストし、システムがそれを実行する。

この分離は極めて重要である。エージェントは必要なものを**記述**するが、実際に何が起こるかを**制御**するのはあなたである。

### 2. 構造化ツール呼び出し

ツール呼び出しとは、関数呼び出しのための**構造化JSON仕様**のことである。モデルは `{"tool": "calculator", "arguments": {"a": 42, "b": 7, "operation": "multiply"}}` のようなJSONを出力し、あなたのコードがそれを検証して実行する。

これはレッスン04の意思決定に似ているが、アクションを選択するのではなく、エージェントが関数呼び出しを指定する点が異なる。

### 3. モデルが選択するアクション

エージェントは**どのツールを使用するか**、そして**どのようなパラメータを渡すか**を決定する。利用可能なツールはあなたが定義するが、状況に応じてどれを使うかはエージェントが選択する。

これがエージェンシーの働きである。エージェントがアクションを選択し、設定しているのだ。

## 重要なルール

モデルはツールを**リクエスト**する。システムはそれらを**実行する**。まだ自律性はない。この分離により、制御性と安全性が確保される。

## （今のところ）やっていないこと

- エージェントループなし ([レッスン 06](06_agent_loop.md))
- 記憶なし ([レッスン 07](07_memory.md))
- ツールの自動実行なし ― ツール呼び出しは引き続き手動で行う

## コード

`agent/agent.py` を見て、`request_tool()` メソッドを確認してください：

```python
def request_tool(self, user_input: str) -> dict | None:
    """
    Have the model request a tool call.
    
    Lesson 05 version.
    
    Args:
        user_input: The user's request
        
    Returns:
        Tool call specification or None if request failed
    """
    prompt = f"""{self.system_prompt}

You are a tool-calling assistant. When asked a math question, you must respond with ONLY valid JSON.

Available tool: calculator
- Parameters: a (number), b (number), operation ("add", "subtract", "multiply", or "divide")

CRITICAL INSTRUCTIONS:
1. Respond with ONLY valid JSON
2. No explanations, no markdown, no other text
3. Start your response with {{ and end with }}

Example format:
{{"tool": "calculator", "arguments": {{"a": 42, "b": 7, "operation": "multiply"}}}}

User request: {user_input}

Response (JSON only):"""
    
    for attempt in range(3):
        response = self.llm.generate(prompt, temperature=0.0)
        parsed = extract_json_from_text(response)
        
        if parsed and "tool" in parsed and "arguments" in parsed:
            return parsed
    
    return None

def execute_tool_call(self, tool_call: dict) -> Any:
    """
    Execute a tool call requested by the model.
    
    Args:
        tool_call: Dictionary with "tool" and "arguments"
        
    Returns:
        Result of the tool execution
    """
    return execute_tool(tool_call["tool"], tool_call["arguments"])
```

注意点：
- **構造化出力** - ツール呼び出しは、レッスン 03 と同様にバリデーション済みのJSON形式となっている。
- **バリデーション** - 「tool」と「arguments」の両方が存在することを確認する。
- **関心の分離** - リクエストと実行は別々のメソッドとなっている。
- **拡張性** - モデルを変更することなく、新しいツールを簡単に追加できる。

## 実行方法

`complete_example.py` を見て、`lesson_05_tools()` メソッドを確認してください：

```python
from agent.agent import Agent

agent = Agent("models/llama-3-8b-instruct.gguf")

tool_call = agent.request_tool("What is 42 * 7?")
print(f"Tool request: {tool_call}")

if tool_call:
    result = agent.execute_tool_call(tool_call)
    print(f"Tool result: {result}")
```

![ツール呼び出しフロー](../diagrams/lesson-05-tool-calling.png)

## レッスン 04 と比較する

**レッスン 04（意思決定）：**

```
Input: "What should I do?"
Choices: ["answer", "calculate", "translate"]
Output: "calculate"
```

エージェントはアクションの一覧から選択する。

**レッスン 05（ツール呼び出し）：**

```
Input: "What is 42 * 7?"
Tool: calculator
Arguments: {"a": 42, "b": 7, "operation": "multiply"}
Result: 294
```

エージェントはパラメータを指定してツール呼び出しを行い、結果を取得する。

## 重要なポイント

### ツールはインターフェースであり、能力ではない。

エージェントに能力があるのではない。あるのはあなただ。エージェントは構造化インターフェースを通じて必要なものを記述し、あなたがその実装を提供する。これにより、コントロールを維持できる。

### 再学習不要

新たな機能を追加するには、新しいツールを追加する。モデルの再学習は不要で、ツールのインターフェースを理解していればよい。これは非常に強力だ。

### 分離による安全性

ツールのリクエストと実行を分離することで、実際に何が起こるかを検証・ログ記録し、制御できる。エージェントは、あなたのコードが許可しない限り、危険な操作を実行することはできない。

### 構造化＝信頼性

レッスン03と04と同じ構造化JSONパターンを使用することで、ツール呼び出しの信頼性と解析可能性を確保できる。モデルが構造化データを出力し、それを検証した上で実行する。

## よくある問題

**「モデルが存在しないツールをリクエストする」**
- ツール名を利用可能なツールと照合して検証する
- プロンプト内で利用可能なツールの明確な例を提示する
- 無効なツール名を適切に処理する

**「引数の型が正しくない」**
- 実行前に引数の型を検証する
- ツールの説明で想定される型を明確にする
- 複雑なツールにはスキーマ検証の利用を検討する

**「モデルがツールをリクエストすべき場面でリクエストしない」**
- ツールを使用すべきタイミングを明確にする
- プロンプト内で例を提示する
- 特定のリクエストタイプではツールの使用を必須にすることを検討する

## 演習

1. 新しいツール（例：「weather」や「search」）を追加してテストする
2. 無効なツール呼び出しを試し、検証がどのように処理するかを確認する
3. ツールのインターフェースを変更し、モデルがどのように適応するかを確認する
4. 異なるパラメータ型（文字列、数値、ブール値）を持つツールを作成する

## 次は何？

[レッスン 06](06_agent_loop.md)では、**エージェントループ**――意思決定とツール呼び出しを一連の繰り返しサイクルとして統合したもの――を作成する。

---

**重要なポイント：** ツール呼び出し ＝ 再学習なしで機能を拡張すること。ツールはユーザーが制御するインターフェースであり、エージェントが持つ能力ではない。