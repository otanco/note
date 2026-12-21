# 概念：OpenAI APIの理解

本ガイドでは、AIエージェント構築の基盤となるOpenAIの言語モデルを扱う上での基本概念について解説する。

## OpenAI APIとは？

OpenAI APIは、GPT-4oやGPT-3.5-turboといった強力な言語モデルへのプログラムによるアクセスを提供する。モデルをローカルで実行する代わりに、OpenAIのサーバーにリクエストを送信し、レスポンスを受け取る。

**主な特徴：**
- **クラウドベース：** モデルはOpenAIのインフラストラクチャ上で動作する
- **従量課金：** トークン消費量に応じて課金される
- **本番環境対応：** エンタープライズ級の信頼性とパフォーマンス
- **最新モデル：** 最新モデルのリリースに即座にアクセス可能

**ローカルLLM（node-llama-cppなど）との比較：**

| 項目 | OpenAI API | ローカルLLM |
|--------|------------|------------|
| **セットアップ** | APIキーのみ | モデルのダウンロード、GPU/RAMが必要 |
| **コスト** | トークン単位の課金 | 初期設定後は無料 |
| **パフォーマンス** | 安定しており、高品質 | ハードウェアに依存 |
| **プライバシー** | データはOpenAIに送信される | 完全にローカル/プライベート |
| **スケーラビリティ** | 無制限（有料） | ハードウェアによる制限あり |

---

## Chat Completions API

### リクエスト・レスポンスサイクル

```
You (Client)                    OpenAI (Server)
     |                                |
     |  POST /v1/chat/completions    |
     |  {                             |
     |    model: "gpt-4o",            |
     |    messages: [...]             |
     |  }                             |
     |------------------------------->|
     |                                |
     |        [Processing...]         |
     |        [Model inference]       |
     |        [Generate response]     |
     |                                |
     |  Response                      |
     |  {                             |
     |    choices: [{                 |
     |      message: {                |
     |        content: "..."          |
     |      }                         |
     |    }]                          |
     |  }                             |
     |<-------------------------------|
     |                                |
```

**重要なポイント：** 各リクエストは独立している。APIは会話履歴を保存しない。

---

## メッセージの役割：会話の構造

各メッセージには、その目的を定める`role`がある：

### 1. システムメッセージ

```typescript
{ role: 'system', content: 'You are a helpful Python tutor.' }
```

**目的：** AIの挙動、性格、能力を定義する

**イメージとしては：**
- AIの「職務記述書」
- エンドユーザーからは見えない
- 制約やガイドラインを定める

**例：**

```typescript
// Specialist agent
"You are an expert SQL database administrator."

// Tone and style
"You are a friendly customer support agent. Be warm and empathetic."

// Output format control
"You are a JSON API. Always respond with valid JSON, never plain text."

// Behavioral constraints
"You are a code reviewer. Be constructive and focus on best practices."
```

**ベストプラクティス：**
- 簡潔かつ具体的に記述する
- メッセージ配列の先頭に配置する
- エージェントの挙動を変更する際に更新する
- 倫理ガイドラインや出力フォーマットに活用する

### 2. ユーザーメッセージ

```typescript
{ role: 'user', content: 'How do I use async/await?' }
```

**目的：** 人間の入力や質問を表す

**イメージとしては：**
- AIに問いかける内容
- プロンプトやクエリ
- 従うべき指示

### 3. アシスタントメッセージ

```typescript
{ role: 'assistant', content: 'Async/await is a way to handle promises...' }
```

**目的：** AIの過去の応答を表す

**イメージとしては：**
- AIの会話履歴
- 後続の質問のためのコンテキスト
- AIがすでに述べた内容

### 会話フローの例

```typescript
[
  { role: 'system', content: 'You are a math tutor.' },
  
  // First exchange
  { role: 'user', content: 'What is 15 * 24?' },
  { role: 'assistant', content: '15 * 24 = 360' },
  
  // Follow-up (knows context)
  { role: 'user', content: 'What about dividing that by 3?' },
  { role: 'assistant', content: '360 ÷ 3 = 120' },
]
```

**重要な理由：** ロール構造により以下が可能になる：
1. **コンテキスト認識：** AIが会話履歴を理解できる
2. **挙動制御：** システムプロンプトが応答を形作る
3. **マルチターンの会話：** 自然なやり取り

---

## ステートレス性：極めて重要な概念

**最も重要な原則：** OpenAIのAPIはステートレスである。

### ステートレスとはどういう意味か？

各API呼び出しは独立している。モデルは過去のリクエストを記憶しない。

```
Request 1: "My name is Alice"
Response 1: "Hello Alice!"

Request 2: "What's my name?"
Response 2: "I don't know your name."  ← No memory!
```

### コンテキストを維持する方法

**会話履歴をすべて送信する必要がある：**

```typescript
const messages: ChatCompletionMessageParam[] = [];

// First turn
messages.push({ role: 'user', content: 'My name is Alice' });
const response1 = await client.chat.completions.create({
    model: 'gpt-4o',
    messages: messages  // ["My name is Alice"]
});
messages.push(response1.choices[0].message);

// Second turn - include full history
messages.push({ role: 'user', content: "What's my name?" });
const response2 = await client.chat.completions.create({
    model: 'gpt-4o',
    messages: messages  // Full conversation!
});
```

### 影響

**メリット：**
- ✅ シンプルなアーキテクチャ（サーバー側の状態を持たない）
- ✅ スケーリングが容易（任意のサーバーで任意のリクエストを処理できる）
- ✅ コンテキストを完全に制御可能（何を含めるかを自身で決定できる）

**課題：**
- ❌ 会話履歴の管理が必要
- ❌ 会話が長くなるほどトークンコストが増加する
- ❌ 独自の記憶・永続化機能を実装する必要がある
- ❌ いずれコンテキストウィンドウの制限に達する

**実用的な解決策：**

```typescript
// Trim old messages when too long
if (messages.length > 20) {
    messages = [messages[0], ...messages.slice(-10)];  // Keep system + last 10
}

// Summarize old context
if (totalTokens > 10000) {
    const summary = await summarizeConversation(messages);
    messages = [systemMessage, summary, ...recentMessages];
}
```

---

## Temperature：ランダム性の制御

Temperatureは、モデルの出力がどの程度「創造的」または「ランダム」になるかを制御する。

### 技術的な仕組み

各トークンを生成する際、モデルは次に来る可能性のあるトークンに確率を割り当てる：

```
Input: "The sky is"
Possible next tokens:
  - "blue"     → 70% probability
  - "clear"    → 15% probability  
  - "dark"     → 10% probability
  - "purple"   → 5% probability
```

**Temperatureはこれらの確率を調整する：**

**Temperature = 0.0（決定論的）**

```
Always pick the highest probability token
"The sky is blue"  ← Same output every time
```

**Temperature = 0.7（バランス型）**

```
Sample probabilistically with slight randomness
"The sky is blue" or "The sky is clear"
```

**Temperature = 1.5（創造的）**

```
Flatten probabilities, allow unlikely choices
"The sky is purple" or "The sky is dancing"  ← More surprising!
```

### 実践的なガイドライン

**Temperature 0.0 - 0.3: 特化型タスク**
- コード生成
- データ抽出
- 事実に基づくQ&A
- 分類
- 翻訳

例：

```typescript
// Extract JSON from text - needs consistency
temperature: 0.1
```

**Temperature 0.5 - 0.9: バランス型タスク**
- 一般的な会話
- カスタマーサポート
- コンテンツの要約
- 教育コンテンツ

例：

```typescript
// Friendly chatbot
temperature: 0.7
```

**Temperature 1.0 - 2.0: 創造的タスク**
- ストーリー執筆
- ブレインストーミング
- 詩・クリエイティブコンテンツ
- バリエーションの生成

例：

```typescript
// Generate 10 different marketing taglines
temperature: 1.3
```

---

## ストリーミング：リアルタイム応答

### 非ストリーミング（デフォルト）

```
User: "Tell me a story"
[Wait...]
[Wait...]
[Wait...]
Response: "Once upon a time, there was a..." (all at once)
```

**メリット：**
- 実装が簡単
- エラー処理が容易
- 処理前に完全なレスポンスを取得できる

**デメリット：**
- 長文のレスポンスでは遅く感じられる
- 生成中のフィードバックがない
- チャットでのユーザーエクスペリエンスが低い

### ストリーミング

```
User: "Tell me a story"
"Once"
"Once upon"
"Once upon a"
"Once upon a time"
"Once upon a time there"
...
```

**メリット：**
- 即時フィードバック
- 高速に感じられる
- ユーザーエクスペリエンスに優れる
- トークンを受信順に処理できる

**デメリット：**
- コードが複雑になる
- エラー処理が困難
- 表示前に完全なレスポンスを確認できない

### それぞれの使い分け

**非ストリーミングの活用シーン：**
- バッチ処理スクリプト
- レスポンス全体を分析する必要がある場合
- シンプルなコマンドラインツール
- 完全な結果を返すAPIエンドポイント

**ストリーミングの活用シーン：**
- チャットインターフェース
- インタラクティブなアプリケーション
- 長文コンテンツの生成
- UXが重要なあらゆるユーザー向けアプリケーション

---

## トークン：LLMの通貨

### トークンとは？

トークンとは、言語モデルが処理する基本単位のことである。厳密には単語ではなく、テキストの断片である。

**トークン化の例：**

```
"Hello world"        → ["Hello", " world"]           = 2 tokens
"coding"             → ["coding"]                    = 1 token
"uncoded"            → ["un", "coded"]               = 2 tokens
```

### トークンが重要な理由

**1. コスト**
トークン（入力＋出力）ごとに料金が発生する：

```
Request: 100 tokens
Response: 150 tokens
Total billed: 250 tokens
```

**2. コンテキストの制限**
各モデルには最大トークン数の制限がある：

```
gpt-4o:        128,000 tokens  (≈96,000 words)
gpt-3.5-turbo: 16,384 tokens   (≈12,000 words)
```

**3. パフォーマンス**
トークン数が増える ＝ 処理時間の長期化とコストの増加

### トークン使用量の管理

**使用量のモニタリング：**

```typescript
console.log(response.usage?.total_tokens);
// Track cumulative usage for budgeting
```

**応答長の制限：**

```typescript
max_tokens: 150  // Cap the response
```

**会話履歴のトリミング：**

```typescript
// Keep only recent messages
if (messages.length > 20) {
    messages = messages.slice(-20);
}
```

**送信前に見積もりを行う：**

```typescript
import { encode } from 'gpt-tokenizer';

const text = "Your message here";
const tokens = encode(text).length;
console.log(`Estimated tokens: ${tokens}`);
```

---

## モデル選定：適切なツールの選択

### GPT-4o：最強のモデル

**最適な用途：**
- 複雑な推論タスク
- コード生成とデバッグ
- 技術的なコンテンツ
- 高い精度が求められるタスク
- 構造化データの取り扱い

**特徴：**
- 最も高性能なモデル
- コストが高い
- GPT-3.5より処理速度が遅い
- 品質が重視される用途に最適

**活用例：**
- 法務文書の分析
- 複雑なコードのリファクタリング
- リサーチおよび分析
- 教育用チュータリング

### GPT-4o-mini：バランス重視の選択肢

**最適な用途：**
- 汎用的なアプリケーション
- コストと性能のバランスが良い
- 日常的なタスクの大半

**特徴：**
- 良好なパフォーマンス
- 適度なコスト
- 高速なレスポンス
- 多くの用途に最適なバランス

**活用例：**
- カスタマーサポート用チャットボット
- コンテンツの要約
- 一般的なQ&A
- 中程度の複雑さのタスク

### GPT-3.5-turbo：スピードの王者

**最適な用途：**
- 大量かつ単純なタスク
- 速度重視のアプリケーション
- 予算重視のプロジェクト
- 分類および抽出

**特徴：**
- 非常に高速
- 最低コスト
- 単純なタスクに適している
- 推論能力は限定的

**活用例：**
- 感情分析
- テキスト分類
- シンプルな書式設定
- 高スループット処理

### 意思決定フレームワーク

```
Is task critical and complex?
├─ YES → GPT-4o
└─ NO
   └─ Is speed important and task simple?
      ├─ YES → GPT-3.5-turbo
      └─ NO → GPT-4o-mini
```

---

## エラー処理とレジリエンス

### よくあるエラーシナリオ

**1. 認証エラー (401)**

```javascript
// Invalid API key
Error: Incorrect API key provided
```

**2. レート制限 (429)**

```javascript
// Too many requests
Error: Rate limit exceeded
```

**3. トークン制限 (400)**

```javascript
// Context too long
Error: This model's maximum context length is 16385 tokens
```

**4. サービスエラー (500)**

```javascript
// OpenAI service issue
Error: The server had an error processing your request
```

### ベストプラクティス

**1. 必ずtry-catchを使用する：**

```typescript
try {
    const response = await client.chat.completions.create({...});
} catch (error) {
    if (error instanceof OpenAI.APIError && error.status === 429) {
        // Implement backoff and retry
    } else if (error instanceof OpenAI.APIError && error.status === 500) {
        // Retry with exponential backoff
    } else {
        // Log and handle appropriately
    }
}
```

**2. リトライロジックを実装する：**

```typescript
async function retryWithBackoff<T>(fn: () => Promise<T>, maxRetries: number = 3): Promise<T | undefined> {
    for (let i = 0; i < maxRetries; i++) {
        try {
            return await fn();
        } catch (error) {
            if (i === maxRetries - 1) throw error;
            await sleep(Math.pow(2, i) * 1000);  // Exponential backoff
        }
    }
}
```

**3. トークン使用量を監視する：**

```typescript
let totalTokens = 0;
totalTokens += response.usage?.total_tokens ?? 0;

if (totalTokens > MONTHLY_BUDGET_TOKENS) {
    throw new Error('Monthly token budget exceeded');
}
```

---

## アーキテクチャパターン

### パターン1：シンプルなリクエスト・レスポンス

**ユースケース：** 単発のクエリ、シンプルな自動化

```typescript
const response = await client.chat.completions.create({
    model: 'gpt-4o',
    messages: [{ role: 'user', content: query }]
});
```

**メリット：** シンプルで分かりやすい
**デメリット：** コンテキストなし、記憶なし

### パターン2：状態保持型の対話

**ユースケース：** チャットアプリケーション、個別指導、カスタマーサポート

```typescript
class Conversation {
    messages: ChatCompletionMessageParam[];

    constructor() {
        this.messages = [
            { role: 'system', content: 'Your behavior' }
        ];
    }
    
    async ask(userMessage: string): Promise<string | null> {
        this.messages.push({ role: 'user', content: userMessage });
        
        const response = await client.chat.completions.create({
            model: 'gpt-4o',
            messages: this.messages
        });
        
        this.messages.push(response.choices[0].message);
        return response.choices[0].message.content;
    }
}
```

**メリット：** コンテキストを保持、自然な対話
**デメリット：** トークンコストが増大、管理が必要

### パターン3：特化型エージェント

**ユースケース：** ドメイン特化型アプリケーション

```typescript
class PythonTutor {
    async help(question: string) {
        return await client.chat.completions.create({
            model: 'gpt-4o',
            messages: [
                { 
                    role: 'system', 
                    content: 'You are an expert Python tutor. Explain concepts clearly with code examples.' 
                },
                { role: 'user', content: question }
            ],
            temperature: 0.3  // Focused responses
        });
    }
}
```

**メリット：** 一貫した挙動、ドメインに最適化
**デメリット：** 柔軟性に欠ける

---

## ハイブリッドアプローチ：プロプライエタリモデルとオープンソースモデルの組み合わせ

実際のプロジェクトでは、最適な解決策はOpenAIかローカルLLMのどちらかを選ぶことではなく、**両者を戦略的に使い分ける**ことである場合が多い。

### なぜハイブリッドアプローチを採用するのか？

**コスト最適化：** コストの高いモデルは必要な場合にのみ使用する
**プライバシー準拠：** 機密データはローカルに保持し、汎用的なタスクにはクラウドを活用する
**パフォーマンスのバランス：** 単純なタスクには高速なローカルモデルを、複雑なタスクには強力なクラウドモデルを
**信頼性：** 一方のサービスがダウンした際の代替手段を確保
**柔軟性：** 各タスクに最適なツールを使い分ける

### 一般的なハイブリッドアーキテクチャ

#### パターン1：階層型処理

```
Simple tasks → Local LLM (fast, free, private)
    ↓ If complex
Complex tasks → OpenAI API (powerful, accurate)
```

**ワークフロー例：**

```typescript
async function processQuery(query: string) {
    const complexity = await assessComplexity(query);
    
    if (complexity < 0.5) {
        // Use local model for simple queries
        return await localLLM.generate(query);
    } else {
        // Use OpenAI for complex reasoning
        return await openai.chat.completions.create({
            model: 'gpt-4o',
            messages: [{ role: 'user', content: query }]
        });
    }
}
```

**活用事例：**
- カスタマーサポート：FAQにはローカルモデル、複雑な問題にはGPT-4
- コード生成：シンプルなスクリプトにはローカル、アーキテクチャにはGPT-4
- コンテンツモデレーション：明らかなケースにはローカル、エッジケースにはクラウド

#### パターン2：プライバシーベースのルーティング

```
Public data → OpenAI (best quality)
Sensitive data → Local LLM (private, secure)
```

**例：**

```typescript
async function handleRequest(data: string, containsSensitiveInfo: boolean) {
    if (containsSensitiveInfo) {
        // Process locally - data never leaves your infrastructure
        return await localLLM.generate(data, { 
            systemPrompt: "You are a HIPAA-compliant assistant" 
        });
    } else {
        // Use cloud for better quality
        return await openai.chat.completions.create({
            model: 'gpt-4o',
            messages: [{ role: 'user', content: data }]
        });
    }
}
```

**活用事例：**
- ヘルスケア：患者データ → ローカル、一般的な医療情報 → OpenAI
- 金融：取引詳細 → ローカル、市場分析 → OpenAI
- 法務：クライアントとのやり取り → ローカル、法的リサーチ → OpenAI

#### パターン3：特化型エージェントエコシステム

```
Agent 1 (Local): Fast classifier
    ↓ Routes to
Agent 2 (OpenAI): Deep analyzer
    ↓ Routes to
Agent 3 (Local): Action executor
```

**例：**

```typescript
class MultiModelAgent {
    async process(input: string) {
        // Step 1: Local model classifies intent (fast, cheap)
        const intent = await localLLM.classify(input);
        
        // Step 2: Route to appropriate handler
        if (intent.requiresReasoning) {
            // Complex reasoning with GPT-4
            const analysis = await openai.chat.completions.create({
                model: 'gpt-4o',
                messages: [{ role: 'user', content: input }]
            });
            return analysis.choices[0].message.content;
        } else {
            // Simple response with local model
            return await localLLM.generate(input);
        }
    }
}
```

**活用事例：**
- 複雑度の異なる多段階パイプライン
- 各エージェントが特化した能力を持つエージェントシステム
- 速度と知能の両方が求められるワークフロー

#### パターン4：開発 vs 本番環境

```
Development → OpenAI (fast iteration, best results)
    ↓ Optimize
Production → Local LLM (cost-effective, private)
```

**ワークフロー：**

```typescript
const MODEL_PROVIDER = process.env.NODE_ENV === 'production' 
    ? 'local' 
    : 'openai';

async function generateResponse(prompt: string) {
    if (MODEL_PROVIDER === 'local') {
        return await localLLM.generate(prompt);
    } else {
        return await openai.chat.completions.create({
            model: 'gpt-4o',
            messages: [{ role: 'user', content: prompt }]
        });
    }
}
```

**戦略：**
1. GPT-4で開発し、迅速に最良の結果を得る
2. プロンプトを微調整し、徹底的にテストする
3. 本番環境ではローカルモデルに切り替える
4. エッジケースではOpenAIに戻す

#### パターン5：アンサンブルアプローチ

```
Query → [Local Model, OpenAI, Another API]
           ↓          ↓            ↓
        Response  Response     Response
           ↓          ↓            ↓
        Aggregator / Validator
                  ↓
            Best Response
```

**例：**

```typescript
async function ensembleGenerate(prompt: string) {
    // Get responses from multiple sources
    const [local, openai, backup] = await Promise.allSettled([
        localLLM.generate(prompt),
        openaiClient.chat.completions.create({
            model: 'gpt-4o',
            messages: [{ role: 'user', content: prompt }]
        }),
        backupAPI.generate(prompt)
    ]);
    
    // Use validator to pick best or combine
    return validator.selectBest([local, openai, backup]);
}
```

**活用事例：**
- 高い信頼性が求められる重要なアプリケーション
- ファクトチェックと検証
- コンセンサスによるハルシネーションの低減

### 費用対効果分析

#### シナリオ：カスタマーサポートチャットボット（1日10,000件の問い合わせ）

**オプションA：OpenAIのみ**

```
10,000 queries × 500 tokens avg = 5M tokens/day
Cost: ~$25-50/day = ~$750-1500/month
Pros: Highest quality, zero infrastructure
Cons: Expensive at scale, privacy concerns
```

**オプションB：ローカルLLMのみ**

```
Infrastructure: $100-500/month (server/GPU)
Cost: $100-500/month
Pros: Predictable costs, private, unlimited usage
Cons: Setup complexity, maintenance, lower quality
```

**オプションC：ハイブリッド（ローカル80%、OpenAI 20%）**

```
8,000 simple queries → Local LLM (free after setup)
2,000 complex queries → OpenAI (~$5-10/day)
Infrastructure: $100-500/month
API costs: $150-300/month
Total: $250-800/month
Pros: Cost-effective, high quality when needed, flexible
Cons: More complex architecture
```

**ほとんどのプロジェクトにおける最適解：ハイブリッド方式** ✓

### 意思決定フレームワーク

```
START: New query arrives
    ↓
Is data sensitive/regulated?
├─ YES → Use local model (privacy first)
└─ NO → Continue
    ↓
Is task simple/repetitive?
├─ YES → Use local model (cost-effective)
└─ NO → Continue
    ↓
Is high accuracy critical?
├─ YES → Use OpenAI (quality first)
└─ NO → Continue
    ↓
Is it high volume?
├─ YES → Use local model (cost at scale)
└─ NO → Use OpenAI (simplicity)
```

### 未来：インテリジェントなモデル選定

高度なシステムは、リアルタイムの要因に基づいてモデルを自動的に選択する：

```typescript
class IntelligentModelSelector {
    async selectModel(query, context) {
        const factors = {
            complexity: await this.analyzeComplexity(query),
            latency: context.userTolerance,
            budget: context.remainingBudget,
            accuracy: context.requiredConfidence,
            privacy: context.dataClassification
        };
        
        // ML model predicts best provider
        const selection = await this.mlSelector.predict(factors);
        
        return {
            provider: selection.provider,  // 'local' | 'openai-mini' | 'openai-4'
            confidence: selection.confidence,
            reasoning: selection.reasoning
        };
    }
}
```

### 重要なポイント

**どちらか一方を選ぶ必要はありません。** 現代のAIアプリケーションでは、タスクごとに適切なモデルを活用することでメリットが得られます：
- **OpenAI / Claude / 自前の大規模オープンソースモデル：** 複雑な推論、極めて高い精度、迅速な開発
- **スケール重視ならローカル：** プライバシー、コスト管理、大量処理、オフライン運用
- **成功には両方を：** コスト効率に優れ、柔軟で信頼性の高い本番システム

最適なアーキテクチャとは、各アプローチの強みを活かしつつ、その弱点を軽減するものである。

---

## エージェントへの備え

ここで扱う概念は、AIエージェントを構築するための**基礎**となる：

### これで以下の点が理解できたはずです：

- **LLMとの対話方法**（APIの基礎）
- **挙動の制御方法**（システムプロンプト）
- **コンテキストの維持方法**（メッセージ履歴）
- **出力の制御方法**（温度、トークン）
- **レスポンスの処理方法**（ストリーミング、エラー）

### エージェントの今後の展望：

- **関数呼び出し / ツール利用** - AIにアクションを実行させる
- **記憶システム** - セッションをまたいだ永続的な状態
- **ReActパターン** - 反復的な推論と観測

**結論：** これらの基礎を習得せずに優れたエージェントを構築することはできない。あらゆるエージェントパターンは、この基盤の上に成り立っている。

---

## 重要なポイント

1. **ステートレス性は強みであり負担でもある：** コンテキストは制御できるが、管理も必要だ
2. **システムプロンプトは秘密兵器だ：** 同一モデル → 異なる挙動
3. **温度設定がすべてを左右する：** タスクの種類に合わせて調整せよ
4. **トークンこそが真の通貨だ：** 使用量を監視し、最適化せよ
5. **モデル選びが重要だ：** 釘を打つのに大槌を使うな
6. **ストリーミングはUXを向上させる：** ユーザー向けアプリケーションで活用せよ
7. **エラーハンドリングは必須だ：** ネットワーク障害は起こるものだ。それを想定して計画を立てよ

---

## 関連記事

- [OpenAI APIドキュメント](https://platform.openai.com/docs/api-reference)
- [OpenAIクックブック](https://cookbook.openai.com/)
- [プロンプトエンジニアリングのベストプラクティス](https://platform.openai.com/docs/guides/prompt-engineering)
- [トークンカウント](https://platform.openai.com/tokenizer)
