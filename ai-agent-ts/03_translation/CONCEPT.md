# コンセプト：システムプロンプトとエージェントの特化

## 概要

この例では、**システムプロンプト**を用いて汎用LLMを**特化型エージェント**へと変換する方法を解説する。重要なポイントは、タスクごとに異なるモデルを用意する必要はなく、異なる指示を用意すればよいということだ。

## システムプロンプトとは？

**システムプロンプト**とは、会話セッション全体を通じてAIの挙動を規定する永続的な指示のことである。

### 例え
誰かを雇う場面を想像してほしい：

```
Without System Prompt          With System Prompt
─────────────────────         ──────────────────────
"Hi, I'm an AI."              "I'm a professional translator
                               with expertise in scientific
"What can I do for you?"            German. I follow strict quality
                              guidelines and output format."
```

## システムプロンプトの仕組み

### コンテキストの構造

```
┌─────────────────────────────────────────────┐
│           CONTEXT WINDOW                    │
│                                             │
│  ┌───────────────────────────────────────┐ │
│  │  SYSTEM PROMPT (Always present)       │ │
│  │  "You are a professional translator..." │
│  │  "Follow these rules..."              │ │
│  └───────────────────────────────────────┘ │
│                    ↓                        │
│  ┌───────────────────────────────────────┐ │
│  │  USER MESSAGES                        │ │
│  │  "Translate this text..."             │ │
│  └───────────────────────────────────────┘ │
│                    ↓                        │
│  ┌───────────────────────────────────────┐ │
│  │  AI RESPONSES                         │ │
│  │  (Shaped by system prompt)            │ │
│  └───────────────────────────────────────┘ │
└─────────────────────────────────────────────┘
```

システムプロンプトはコンテキストの最上位に位置し、**あらゆる**応答に影響を与える。

## エージェントの特化パターン

### 変換フロー

```
┌──────────────────┐    ┌─────────────────┐    ┌──────────────────┐
│  General Model   │ +  │ System Prompt   │ =  │ Specialized Agent│
│                  │    │                 │    │                  │
│ • Knows many     │    │ • Define role   │    │ • Translation    │
│   things         │    │ • Set rules     │    │   Agent          │
│ • No specific    │    │ • Constrain     │    │ • Coding Agent   │
│   role           │    │   output        │    │ • Analysis Agent │
└──────────────────┘    └─────────────────┘    └──────────────────┘
```

### 特化例

**翻訳エージェント（本例）：**

```
System Prompt = Role + Rules + Output Format
```

**コードアシスタント：**

```javascript
systemPrompt: "You are an expert programmer. 
Always provide working code with comments.
Explain complex logic."
```

**データアナリスト：**

```javascript
systemPrompt: "You are a data analyst.
Always show your calculations step-by-step.
Cite data sources when available."
```

## 効果的なシステムプロンプトの構成要素

### 5つの構成要素

```
┌─────────────────────────────────────────┐
│  1. ROLE DEFINITION                     │
│  "You are a [specific role]..."         │
├─────────────────────────────────────────┤
│  2. TASK DESCRIPTION                    │
│  "Your goal is to..."                   │
├─────────────────────────────────────────┤
│  3. BEHAVIORAL RULES                    │
│  "Always do X, Never do Y..."           │
├─────────────────────────────────────────┤
│  4. OUTPUT FORMAT                       │
│  "Format your response as..."           │
├─────────────────────────────────────────┤
│  5. CONSTRAINTS                         │
│  "Do NOT include..."                    │
└─────────────────────────────────────────┘
```

### 本例の構成

```
Role:        "Professional scientific translator"
Task:        "Translate English to German with precision"
Rules:       8 specific translation guidelines
Format:      Idiomatic German, scientific style
Constraints: "ONLY translated text, no explanation"
```

## 詳細なシステムプロンプトが重要な理由

### 比較検証

**最小限のシステムプロンプト：**

```typescript
systemPrompt: "Translate to German"
```

**結果：**
- 不要な説明が付加される場合がある
- 用語の一貫性がない
- フォーマル度が混在している
- 余計な会話調のテキストが含まれる

**詳細なシステムプロンプト（本例）：**

```typescript
systemPrompt: `You are a professional translator...
- Rule 1: Preserve technical accuracy
- Rule 2: Use idiomatic German
- Rule 3: Follow scientific conventions
...
DO NOT add any explanations`
```

**結果：**
- ✅ 品質が一貫している
- ✅ 用語が正しい
- ✅ フォーマットが適切
- ✅ 翻訳出力のみ

### 品質への影響

```
Detail Level          Output Quality
───────────         ─────────────────
Very minimal  →     Unpredictable
Basic role    →     Somewhat consistent
Detailed      →     Highly consistent ⭐
Over-detailed →     May confuse model
```

## システムプロンプトの設計パターン

### パターン1：ロールプレイング

```
"You are a [profession] with expertise in [domain]..."
```

モデルにその視点を採用させる。

### パターン2：ルールベース

```
"Follow these rules:
1. Always...
2. Never...
3. When X, do Y..."
```

明示的な制約により、予測可能な挙動が得られる。

### パターン3：出力フォーマット

```
"Format your response as:
- JSON
- Markdown
- Plain text only
- Step-by-step list"
```

応答の構造を制御する。

### パターン4：文脈認識

```
"You remember: [previous facts]
You know that: [domain knowledge]
Current situation: [context]"
```

モデルに関連情報を事前学習させる。

## AIエージェントとの関連性

### エージェント = モデル + システムプロンプト + ツール

```
┌────────────────────────────────────────────┐
│             AI Agent                       │
│                                            │
│  ┌──────────────────────────────────────┐ │
│  │  System Prompt (Agent's "Identity")  │ │
│  └──────────────────────────────────────┘ │
│                  ↓                         │
│  ┌──────────────────────────────────────┐ │
│  │  LLM (Agent's "Brain")               │ │
│  └──────────────────────────────────────┘ │
│                  ↓                         │
│  ┌──────────────────────────────────────┐ │
│  │  Tools (Agent's "Hands") [Optional]  │ │
│  └──────────────────────────────────────┘ │
└────────────────────────────────────────────┘
```

**この例では：**
- システムプロンプト：「あなたは翻訳者です...」
- LLM：Apertus-8Bモデル
- ツール：なし（翻訳はモデル自身が行う）

**より複雑なエージェントでは：**
- システムプロンプト：「あなたはリサーチアシスタントです...」
- LLM：任意のモデル
- ツール：ウェブ検索、電卓、ファイルアクセスなど

## 実践的な応用例

### 1. ドメイン特化

```
Medical → "You are a medical professional..."
Legal → "You are a legal expert..."
Technical → "You are an engineer..."
```

### 2. 出力制御

```
JSON API → "Always respond in valid JSON"
Markdown → "Format all responses as markdown"
Code → "Only output executable code"
```

### 3. 行動制約

```
Concise → "Use maximum 2 sentences"
Detailed → "Explain thoroughly with examples"
Neutral → "Avoid opinions, state only facts"
```

### 4. 多言語対応

```
systemPrompt: `You are a multilingual assistant.
Respond in the same language as the input.`
```

## チャットラッパーの解説

モデルによって必要な会話形式が異なる：

```
Model Type        Format Needed         Wrapper
──────────────   ───────────────────   ─────────────────
Llama 2/3        Llama format          LlamaChatWrapper
GPT-style        ChatML format         ChatMLWrapper
Harmony models   Harmony format        HarmonyChatWrapper
```

**機能：**

```
Your Message → [Chat Wrapper] → Formatted Prompt → Model
                    ↓
          Adds special tokens:
          <|system|>, <|user|>, <|assistant|>
```

ラッパーは、どの部分がシステムプロンプトで、どれがユーザーメッセージであるかなどをモデルが確実に理解できるようにする。

## 重要なポイント

1. **システムプロンプトは強力**：モデルの挙動を根本的に変える
2. **詳細であるほど良い**：指示が具体的であるほど、結果の一貫性が高まる
3. **構造が重要**：役割 + ルール + フォーマット + 制約
4. **再学習は不要**：同じモデルで、異なる挙動を実現できる
5. **エージェントの基盤**：システムプロンプトは、特化型エージェントを構築するための第一歩である

## 進化の道筋

```
1. Basic Prompting           (intro.ts)
       ↓
2. System Prompts            (translation.ts) ← You are here
       ↓
3. System Prompts + Tools    (simple-agent.ts)
       ↓
4. Multi-turn reasoning      (react-agent.ts)
       ↓
5. Full Agent Systems
```

この例では、指示を通じて特化させる方法を示すことで、基本的なLLMの利用と真のエージェント挙動との橋渡しを行う。
