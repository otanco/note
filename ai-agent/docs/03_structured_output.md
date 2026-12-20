# レッスン 03  -  出力の信頼性を高める

## どのような問いに答えるのか？

**「自由形式のテキストの解析を止めるにはどうすればいいか？」**

自由形式の回答は予測不能だ。モデルが説明を付け加えることもあれば、異なる形式を用いることもあるし、ハルシネーションを起こすこともある。私たちに必要なのは**構造**だ。

## 作成するもの

以下の機能を備えたシステム：
- JSON出力を強制する
- レスポンスを検証する
- 失敗時に再試行する

## 新たに導入される概念

### 1. 出力コントラクト

**出力コントラクト**とは、モデルが返すべき内容を規定した仕様のことである。「質問に答えよ」ではなく、「このスキーマに合致するJSONを返せ」と記述する。

```json
{
  "answer": string,
  "confidence": "high" | "medium" | "low"
}
```

### 2. 信頼の境界

LLMの出力を直接信頼してはならない。必ず以下を行うこと：
1. パースする
2. 検証する
3. 失敗に対処する

これが最初の「エンジニアリング」の局面――LLMを誤りうるコンポーネントとして扱うということだ。

### 3. 検証

検証により、出力がコントラクトに適合していることを確認する：
- 有効なJSONか？
- 必須フィールドは揃っているか？
- 値の型は正しいか？

## コード

`agent/agent.py` を見て、`generate_structured()` メソッドを確認してほしい：

```python
def generate_structured(self, user_input: str, schema: str) -> dict | None:
    """
    Generate structured JSON output with validation and retries.
    
    Lesson 03 version.
    
    Args:
        user_input: The user's question or request
        schema: JSON schema description
        
    Returns:
        Parsed JSON dictionary or None if all retries failed
    """
    prompt = f"""{self.system_prompt}

CRITICAL INSTRUCTIONS:
1. Respond with ONLY valid JSON
2. No explanations, no markdown, no extra text before or after the JSON
3. Start your response with {{ and end with }}

Schema you must follow:
{schema}

User request: {user_input}

Response (JSON only):"""
    
    # Try up to 3 times
    for attempt in range(3):
        response = self.llm.generate(prompt, temperature=0.0)
        parsed = extract_json_from_text(response)
        
        if parsed is not None:
            return parsed
    
    return None
```

以下の項目を追加した点に注目してほしい：
- **厳格な指示** - 明示的にJSONのみを求める「CRITICAL INSTRUCTIONS」
- **温度制御** - より決定論的で一貫した出力を得るための `temperature=0.0`
- **JSON抽出** - モデルが余分なテキストを追加した場合に対応する `extract_json_from_text()`
- **リトライロジック** - 有効なJSONを取得するための最大3回の試行により、確率的な挙動を信頼性の高い結果へと変える

## 実行方法

`complete_example.py` を見て、`lesson_03_structured()` メソッドを確認してほしい：

```python
from agent.agent import Agent

agent = Agent("models/llama-3-8b-instruct.gguf")

schema = '''
{
  "topic": string,
  "difficulty": "beginner" | "intermediate" | "advanced"
}
'''

result = agent.generate_structured(
    "Explain quantum computing",
    schema
)

print(result)
# {"topic": "'quantum computing", "difficulty": "advanced"}
```

## これが重要な理由

### 以前（自由形式テキスト）

```
Output: "Okay! This task is medium difficulty. I'd suggest building..."
```

- パース不可
- 一貫性がない
- 信頼性に欠ける

### 変更後（構造化）

```
Output: {'topic': 'quantum computing', 'difficulty': 'advanced'}
```

- パース可能
- 予測可能
- 検証済み

## 重要なポイント

### LLMは確率的である

初回で必ずしも有効なJSONを出力するとは限らない。リトライを行うことで、確率的な挙動が信頼性の高い挙動に変わる。

### 構造は巧妙さに勝る

検証機能を備えたシンプルなプロンプトは、検証機能のない巧妙なプロンプトに勝る。

### これがエンジニアリングだ

LLMをシステムのコンポーネントとして扱っている：
- 入力：プロンプト + スキーマ
- 出力：検証済みデータまたはエラー
- リトライ：検証に失敗した場合

## よくある問題

**「モデルがJSONの前に説明を追加してしまう」**
- ヘルパー `extract_json_from_text()` を使用する（テキスト内のJSONを抽出する）
- プロンプトで「有効なJSONのみ」であることを強調する

**「依然として無効なレスポンスが返ってくる」**
- 温度を下げて、より決定論的な出力を得る
- スキーマをより具体的に指定する
- 構造化出力向けに学習済みのモデルを使用する

**「リトライでトークンを消費しすぎる」**
- 通常は3回のリトライで十分である
- リトライ回数を追跡してモデルの品質を監視する

## 次はどうする？

[レッスン 04](04_decision_making.md)では、**意思決定**を追加する。モデルが単に質問に答えるのではなく、アクションを選択するようになる。

---

**重要なポイント：** 構造化出力 + 検証 = 信頼性の高いエージェント。