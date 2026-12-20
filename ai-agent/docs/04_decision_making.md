# レッスン 04  -  LLMによる意思決定

## どのような問いに答えるのか？

**「モデルは単に回答するだけでなく、何をすべきか判断できるのか？」**

これが**主体性**の最初の瞬間である。モデルは生成テキストで応答するのではなく、有限の選択肢の中から行動を選択する。

## 作成するもの

以下のような意思決定システム：
- モデルに有限の選択肢を提示する
- モデルにちょうど1つの選択肢を選ばせる
- 決定を検証し、失敗した場合は再試行する
- 決定に基づいて実行をルーティングする

## 新たに導入される概念

### 1. 意思決定スキーマ

**意思決定スキーマ**とは、モデルが選択しなければならない有限の選択肢の集合である。モデルは自由形式のテキストを生成するのではなく、「answer_question」、「summarize_text」、「translate」といったあらかじめ定義されたアクションの中から選択する。

これにより出力空間が劇的に制約される。無限に考えられる応答がある代わりに、有効な選択肢はわずか数種類に限られる。

### 2. ルーティングロジック

一度決定が下されると、コードはそれに基づいて実行を**ルーティング**できる。モデルが「summarize_text」を選択した場合は要約関数を呼び出し、「translate」を選択した場合は翻訳関数を呼び出す。

このように、エージェントは「何をするか」を「決定」した内容に応じて、異なる経路をたどる。

### 3. 意図検出

ユーザー入力を意思決定問題として捉えることで、**意図検出**を行っていることになる。モデルはユーザーが何を求めているかを分析し、それを利用可能なアクションのいずれかにマッピングする。

これは、自由記述文を解析して意図を把握しようとするよりもシンプルだ。

## （今のところ）やっていないこと

- ツールなし ([レッスン 05](05_tools.md))
- エージェントループなし ([レッスン 06](06_agent_loop.md))
- 記憶なし ([レッスン 07](07_memory.md))
- 計画なし ([レッスン 08](08_planning.md))

## コード

`agent/agent.py` を見て、`decide()` メソッドを確認してください：

```python
def decide(self, user_input: str, choices: list[str]) -> str | None:
    """
    Make the model choose from a finite set of options.
    
    Lesson 04 version.
    
    Args:
        user_input: The input to make a decision about
        choices: List of possible actions/decisions
        
    Returns:
        The chosen action or None if decision failed
    """
    options = "\n".join(f"- {choice}" for choice in choices)
    
    prompt = f"""{self.system_prompt}

You must choose ONE of the following options. Respond with ONLY valid JSON.

CRITICAL INSTRUCTIONS:
1. Respond with ONLY valid JSON
2. No explanations, no markdown, no other text
3. Start your response with {{ and end with }}

Available choices:
{options}

Required JSON format:
{{"decision": "one_of_the_choices_above"}}

User request: {user_input}

Response (JSON only):"""
    
    for attempt in range(3):
        response = self.llm.generate(prompt, temperature=0.0)
        parsed = extract_json_from_text(response)
        
        if parsed and "decision" in parsed:
            decision = parsed["decision"]
            if decision in choices:
                return decision
    
    return None
```

以下の点を追加したことに注目してください：
- **有限の選択肢空間** - モデルはあらかじめ定義されたリストから選択する必要があり、何も生成してはならない。
- **検証** - 決定内容が実際に選択肢リストに含まれているかを確認する。
- **構造化出力** - レッスン 03 と同じJSON抽出パターンを使用。
- **リトライロジック** - 有効な決定を得るまで最大3回まで試行する。

## 実行方法

`complete_example.py` を見て、`lesson_04_decisions()` メソッドを確認してください：

```python
from agent.agent import Agent

agent = Agent("models/llama-3-8b-instruct.gguf")

decision = agent.decide(
    "Can you summarize this article for me?",
    choices=["answer_question", "summarize_text", "translate"]
)

print(decision)
# Output: "summarize_text"
```

## レッスン 03 と比較する

**レッスン 03（構造化出力）：**

```
Input: "What is AI?"
Output: {"answer": "AI is...", "confidence": "high"}
```

モデルは、自ら生成した値を含む構造化データを生成する。

**レッスン 04（意思決定）：**

```
Input: "Summarize this article"
Choices: ["answer_question", "summarize_text", "translate"]
Output: "summarize_text"
```

モデルはあらかじめ定義された選択肢から選択する。生成は行わず、選択のみを行う。

## 重要なポイント

### 選択 vs 生成

モデルはもはやコンテンツを生成しているのではなく、**有限の行動空間から選択**している。これは自由形式の生成とは根本的に異なり、はるかに予測可能である。

### 主体性はここから始まる

ここからエージェントが「エージェントらしく」なり始める。単に応答するのではなく、何をすべきかを選択しているのだ。選択肢自体は単純かもしれないが、そのパターンが重要である。

### 制約あり＝信頼性が高い

選択肢を小規模で明確に定義されたセットに限定することで、システムの信頼性を高めることができる。モデルが新たな行動をハルシネーションすることはできず、リストの中から選択しなければならない。

### 検証は極めて重要である

決定内容が実際に選択肢リストに含まれているか、必ず検証すること。モデルは決定のように見えるものの、許可されたセットに含まれていないものを返す可能性がある。

## よくある問題

**「モデルがリストにない選択肢を返してくる」**
- 選択肢リストと照らし合わせて検証する（コードではこのように処理している）
- 選択肢名を明確かつ曖昧さのないものにする
- より明示的な指示を添えてリトライを検討する

**「すべての決定がランダムに見える」**
- 選択肢が意味的に明確に区別されているか確認する
- ユーザー入力が実際に選択肢に関連しているか確認する
- より決定論的な選択を行うため、温度をさらに下げる

**「モデルが説明を付け加える」**
- ヘルパー関数 `extract_json_from_text()` がこれに対応する
- より明確な指示が有効である（コードに既に実装済み）
- 余計なテキストが含まれる回答を拒否することを検討する

## 演習

1. 5つ以上の選択肢からなる決定を作成し、さまざまな入力をテストする
2. 曖昧な入力を試し、モデルがどの選択肢を選ぶか確認する
3. 「none_of_the_above」という選択肢を追加し、どのような場合にそれが選択されるか確認する
4. 温度0.0と0.5での決定結果を比較する

## 次は何？

[レッスン 05](05_tools.md)では、**ツール**――エージェントがテキスト生成の枠を超えてリクエストできる機能――について解説する。

---

**重要なポイント：** 意思決定＝主体性。エージェントは単に応答するのではなく、選択を行う。選択肢を制限することで、挙動が予測可能になる。