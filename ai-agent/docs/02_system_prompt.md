# レッスン 02  -  モデルに役割を与える

## どのような質問に答えるのか？

**「なぜ同じモデルでも挙動が異なるのか？」**

LLMが、技術エキスパートやクリエイティブライター、親切なアシスタントといった異なるペルソナのように振る舞えることに、おそらくお気づきだろう。一体どのような仕組みなのだろうか。

## 作成するもの

**システムプロンプト**を用いて、以下を行うスクリプト：
- モデルに特定の役割を割り当てる
- 挙動を安定させる
- トーンやフォーマットを制御する

## 新たに導入される概念

### 1. システムプロンプト

**システムプロンプト**とは、モデルの応答方法を規定する指示のことだ。会話を始める前に、相手に役割を与えるようなものである。

システムプロンプトの例：

```
"You are a calm, precise teacher who explains concepts simply."
```

```
"You are a creative writer who uses vivid imagery."
```

```
"You are a code reviewer who finds bugs and suggests improvements."
```

### 2. 指示の階層構造

ほとんどのモデルはこの階層構造を理解している：
1. **システムプロンプト** - 全体的な挙動と役割
2. **ユーザープロンプト** - 実際の質問やリクエスト

システムプロンプトはより高い「優先度」を持ち、モデルがユーザープロンプトをどのように解釈するかを導く。

### 3. 挙動の制御

挙動 ≠ 知能。挙動 ＝ 指示。

同一のモデルでも以下が可能：
- 専門的またはカジュアルな表現（トーン）
- 詳細または簡潔な記述（長さ）
- 創造的または事実に基づいた表現（スタイル）

すべてはシステムプロンプトに基づいている。

## （今のところ）行っていないこと

- 構造化出力なし ([レッスン 03](03_structured_output.md))
- 意思決定なし ([レッスン 04](04_decision_making.md))
- ツールなし ([レッスン 05](05_tools.md))
- 記憶なし ([レッスン 07](07_memory.md))

## コード

`agent/agent.py` を参照し、`generate_with_role()` メソッドを確認してください：

```python
def generate_with_role(self, user_input: str) -> str:
    """
    Generate with a system prompt to shape behavior.
    """
    # Use a format that doesn't confuse the model
    prompt = f"""{self.system_prompt}

User: {user_input}
Assistant:"""
    
    response = self.llm.generate(prompt)
    # Clean up any potential tag artifacts
    response = response.replace('<SYSTEM>', '').replace('</SYSTEM>', '')
    response = response.replace('<USER>', '').replace('</USER>', '')
    return response.strip()
```

以下の項目を追加した点にご注目ください：
- 冒頭のシステムプロンプト
- 会話用のシンプルな「User:」 /「Assistant:」形式
- 表示される可能性のあるタグの残骸を削除するクリーンアップコード

## 実行方法

`complete_example.py` を参照し、`lesson_02_with_role()` メソッドを確認してください：

```python
from agent.agent import Agent

agent = Agent("models/llama-3-8b-instruct.gguf")

# The agent has a default system prompt:
# "You are a calm, precise, and helpful AI assistant..."

response = agent.generate_with_role("What is an AI agent?")
print(response)
```

## レッスン 01 と比較する

**システムプロンプトなし ([レッスン 01](01_basic_llm_chat.md)):**

```
Input: "What is an AI agent?"
Output: "An AI agent is a system that perceives its environment and acts autonomously to achieve specified goals. It processes information, makes decisions, and can adapt to changing conditions using machine learning algorithms..."
```

**システムプロンプトあり：**

```
Input: "What is an AI agent?"
Output: "Think of an AI agent as a helpful assistant that can observe what's happening around it and take actions to help you accomplish tasks. Like how a thermostat watches the temperature and adjusts heating automatically - but much more sophisticated."
```

同じ質問。同じモデル。異なる挙動。

## システムプロンプトの威力

### 例 1：技術エキスパート

```python
agent.system_prompt = "You are a senior software engineer who explains concepts with code examples."
```

### 例 2：ELI5（5歳児に教えるように説明して）

```python
agent.system_prompt = "You explain complex topics using simple words and everyday analogies."
```

### 例 3：簡潔な回答者

```python
agent.system_prompt = "You give accurate answers in 1-2 sentences maximum. No elaboration unless asked."
```

## 重要なポイント

### 挙動は設定可能

モデルを変更するのではなく、その出力に対する**制約**を変更するのである。モデルは引き続きトークンを予測するが、システムプロンプトが確率をシフトさせるだけだ。

### 一貫性が向上する

システムプロンプトがない場合、モデルは次のような挙動を示す可能性がある：
- ある時はフォーマルな回答を、次の時はカジュアルな回答をする
- ある時は冗長に、別の時は簡潔に述べる
- トーンに一貫性がない

システムプロンプトは**挙動の一貫性**を生み出す。

### 依然として確率的

システムプロンプトを使用しても、回答にはばらつきが生じる。ただし、それは設定した**制約の範囲内で**のばらつきである。

## 一般的なシステムプロンプトのパターン

### 1. 役割の定義

```
You are a [role] who [behavior].
```

### 2. 制約の設定

```
You must [requirement]. You never [prohibition].
```

### 3. 出力形式

```
Always respond with [format]. Use [style].
```

### 4. 組み合わせ

```
You are a helpful assistant. 
You explain concepts clearly using examples.
You keep responses under 100 words unless asked to elaborate.
```

## よくある問題

**「モデルがシステムプロンプトを無視する」**
- モデルによっては、システムプロンプトへの追従力に差がある。
- より明示的かつ具体的に記述してみよう。
- より強い表現を使う（「～してみてください」ではなく「～しなければなりません」）。

**「応答にまだばらつきがある」**
- これは正常な挙動だ — LLMは確率的なモデルである。
- `temperature` を下げると、より一貫性が高まる。
- [レッスン 03](03_structured_output.md) で検証を追加する。

**「システムプロンプトが長すぎる」**
- 100〜200単語以内に収めよう。
- トークン数が増える ＝ ユーザー入力と応答に使えるスペースが減る。

## 演習

1. さまざまなシステムプロンプトを試して、挙動の変化を観察しよう。
2. 応答を極めて簡潔にするシステムプロンプトを作成しよう。
3. 応答を非常に詳細にするシステムプロンプトを作成しよう。
4. 矛盾する指示を試してみてみよう（どちらが優先されるか？）。

## 次は何？

[レッスン 03](03_structured_output.md)では、応答の信頼性を高め、解析可能にするために**構造化出力**を追加する。自由形式のテキストではなく、検証済みのJSONを取得する。

---

**重要なポイント：** 挙動は知能ではない。制約である。システムプロンプトは、汎用モデルを特定のアシスタントへと変える。