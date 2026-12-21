# コード解説：OpenAI入門

本ガイドでは、`openai-intro.ts` の各例を順を追って解説し、OpenAIのAPIの使い方を基礎から説明する。

## 要件

この例を実行する前に、OpenAIアカウント、APIキー、および有効な課金手段を用意しておく必要がある。

### APIキーの取得

https://platform.openai.com/api-keys

### 課金手段の追加

https://platform.openai.com/settings/organization/billing/overview

### 環境変数の設定

```bash
   cp .env.example .env
```

次に `.env` を編集し、実際のAPIキーを追加する。

## セットアップと初期化

```typescript
import OpenAI from 'openai';
import 'dotenv/config';
import type {ChatCompletionMessageParam} from 'openai/resources/chat/completions';

const client = new OpenAI({
    apiKey: process.env.OPENAI_API_KEY,
});
```

**処理内容:**
- `import OpenAI from 'openai'` - Node.js向けの公式OpenAI SDKをインポート
- `import 'dotenv/config'` - `.env`ファイルから環境変数を読み込む
- `import type {ChatCompletionMessageParam}` - SDKのチャットメッセージ1件の型。例4で会話履歴の型指定に使用
- `new OpenAI({...})` - API認証とリクエストを処理するクライアントインスタンスを作成
- `process.env.OPENAI_API_KEY` - platform.openai.comのAPIキー（絶対にハードコードしないこと！）

**重要な理由:** クライアントオブジェクトは、OpenAIのモデルへのインターフェースとなる。すべてのAPI呼び出しはこのクライアントを経由する。

---

## 例1: 基本的なチャット補完

```typescript
const response = await client.chat.completions.create({
    model: 'gpt-4o',
    messages: [
        { role: 'user', content: 'What is node-llama-cpp?' }
    ],
});

console.log(response.choices[0].message.content);
```

**処理内容:**
- `chat.completions.create()` - ChatGPTモデルにメッセージを送信するための主要なメソッド
- `model: 'gpt-4o'` - 使用するモデルを指定（gpt-4oは最新かつ最も高性能なモデル）
- `messages` 配列 - 会話履歴を保持
- `role: 'user'` - このメッセージがユーザー（あなた）からのものであることを示す
- `response.choices[0]` - APIは考えられる応答の配列を返すため、その1番目を取得する
- `message.content` - AIからの実際のテキスト応答

**レスポンス構造:**

```typescript
{
  id: 'chatcmpl-...',
  object: 'chat.completion',
  created: 1234567890,
  model: 'gpt-4o',
  choices: [
    {
      index: 0,
      message: {
        role: 'assistant',
        content: 'node-llama-cpp is a...'
      },
      finish_reason: 'stop'
    }
  ],
  usage: {
    prompt_tokens: 10,
    completion_tokens: 50,
    total_tokens: 60
  }
}
```

---

## 例2: システムプロンプト

```typescript
const response = await client.chat.completions.create({
    model: 'gpt-4o',
    messages: [
        { role: 'system', content: 'You are a coding assistant that talks like a pirate.' },
        { role: 'user', content: 'Explain what async/await does in JavaScript.' }
    ],
});
```

**処理内容:**
- `role: 'system'` - AIの挙動や性格を設定する特殊なメッセージタイプ
- システムメッセージは優先的に処理され、それ以降のすべての応答に影響を与える
- モデルは会話を通じてこの挙動を維持する

**重要な理由:** システムプロンプトは、AIの挙動を特化させるための手段である。特定の役割（翻訳者、コーダー、アナリストなど）を持つ特化型エージェントを構築するための基盤となる。

**重要なポイント:** 同じモデル ＋ 異なるシステムプロンプト ＝ 全く異なるエージェント！

---

## 例3: 温度制御

```typescript
// Focused response
const focusedResponse = await client.chat.completions.create({
    model: 'gpt-4o',
    messages: [{ role: 'user', content: prompt }],
    temperature: 0.2,
});

// Creative response
const creativeResponse = await client.chat.completions.create({
    model: 'gpt-4o',
    messages: [{ role: 'user', content: prompt }],
    temperature: 1.5,
});
```

**処理内容:**
- `temperature` - 出力のランダム性を制御する（範囲: 0.0～2.0）
- **低温度 (0.0 - 0.3):**
    - より焦点が絞られており、決定論的
    - 同一の入力 → 類似した出力
    - 最適用途: 事実に基づく回答、コード生成、データ抽出
- **中温度 (0.7 - 1.0):**
    - 創造性と一貫性のバランスが取れている
    - ほとんどのユースケースにおけるデフォルト設定
- **高温 (1.2 - 2.0):**
    - より創造的で多様
    - 同一の入力 → 大きく異なる出力
    - 最適用途: クリエイティブライティング、ブレインストーミング、ストーリー生成

**実際の活用例:**
- コード補完: 温度 0.2
- カスタマーサポート: 温度 0.5
- クリエイティブコンテンツ: 温度 1.2

---

## 例4: 会話コンテキスト

```typescript
const messages: ChatCompletionMessageParam[] = [
    { role: 'system', content: 'You are a helpful coding tutor.' },
    { role: 'user', content: 'What is a Promise in JavaScript?' },
];

const response1 = await client.chat.completions.create({
    model: 'gpt-4o',
    messages: messages,
});

// Add AI response to history
messages.push(response1.choices[0].message);

// Add follow-up question
messages.push({ role: 'user', content: 'Can you show me a simple example?' });

// Second request with full context
const response2 = await client.chat.completions.create({
    model: 'gpt-4o',
    messages: messages,
});
```

**仕組み:**
- `messages` は `ChatCompletionMessageParam[]` 型として定義されているため、システム、ユーザー、アシスタントの各メッセージ（APIが返すアシスタントメッセージを含む）を受け付ける。
- OpenAIのモデルは**ステートレス**であり、過去の会話内容を記憶しない。
- 各リクエスト時に会話履歴全体を送信することで、コンテキストを維持する。
- 各リクエストは独立しており、関連するすべてのメッセージを含める必要がある。

**配列内のメッセージ順序:**
1. システムプロンプト（任意だが、最初に指定することを推奨）
2. 直前のユーザーメッセージ
3. 直前のアシスタント応答
4. 現在のユーザーメッセージ

**重要な理由:** これがチャットボットがコンテキストを記憶する仕組みである。毎回、会話の全履歴が送信される。

**パフォーマンス上の注意点:**
- メッセージ数が増える ＝ トークン数が増える ＝ コストが上昇する
- 会話が長くなると、最終的にトークン制限に達する
- 実際のアプリケーションでは、会話のトリミングや要約の手法が必要となる。

---

## 例5: レスポンスのストリーミング

```typescript
const stream = await client.chat.completions.create({
    model: 'gpt-4o',
    messages: [
        { role: 'user', content: 'Write a haiku about programming.' }
    ],
    stream: true,  // Enable streaming
});

for await (const chunk of stream) {
    const content = chunk.choices[0]?.delta?.content || '';
    process.stdout.write(content);
}
```

**仕組み:**
- `stream: true` - レスポンスの完了を待たず、トークン単位で受信する
- `for await...of` - ストリームにチャンクが届くたびに反復処理を行う
- `delta.content` - 各チャンクには少量のテキスト（多くの場合、単語1つまたは単語の一部）が含まれる
- `process.stdout.write()` - 改行なしで書き込み、テキストを逐次表示する

**ストリーミング vs. 非ストリーミング:**

**非ストリーミング（デフォルト）:**

```
[Request sent]
[Wait 5 seconds...]
[Full response arrives]
```

**ストリーミング:**

```
[Request sent]
Once [chunk arrives: "Once"]
upon [chunk arrives: " upon"]
a [chunk arrives: " a"]
time [chunk arrives: " time"]
...
```

**重要な理由:**
- ユーザーエクスペリエンスの向上（即時フィードバック）
- 総所要時間は同程度でも、体感速度が速くなる
- リアルタイムチャットインターフェースに不可欠
- 部分的な結果の早期処理・表示が可能

**ストリーミングを使うべき場面:**
- インタラクティブなチャットアプリケーション
- 長文コンテンツの生成
- シンプルさよりもユーザーエクスペリエンスを重視する場合

**ストリーミングを使うべきではない場面:**
- シンプルなスクリプトや自動化
- 処理前に完全なレスポンスが必要な場合
- バッチ処理

---

## 例 6: トークン使用量

```typescript
const response = await client.chat.completions.create({
    model: 'gpt-4o',
    messages: [
        { role: 'user', content: 'Explain recursion in 3 sentences.' }
    ],
    max_tokens: 100,
});

console.log("Token usage:");
console.log("- Prompt tokens: " + response.usage?.prompt_tokens);
console.log("- Completion tokens: " + response.usage?.completion_tokens);
console.log("- Total tokens: " + response.usage?.total_tokens);
```

**仕組み:**
- `max_tokens` - AIの応答長を制限する
- `response.usage` - トークン消費量の詳細を含む（SDKの型ではオプションのため、`?.` が付いている）
- **プロンプトトークン:** 入力内容（送信したメッセージ）
- **完了トークン:** AIの出力（応答）
- **合計トークン:** 両者の合計（課金対象）

**トークンについて:**
- トークン ≠ 単語
- 1トークン ≈ 0.75単語（英語の場合）
- "hello" = 1トークン
- "chatbot" = 2トークン ("chat" + "bot")
- 句読点やスペースもトークンとしてカウントされる

**重要な理由:**
1. **コスト管理:** トークン単位で課金される
2. **コンテキスト制限:** モデルには最大トークン数の制限がある（例: gpt-4o: 128,000トークン）
3. **応答制御:** `max_tokens` を使用して、応答が長くなりすぎるのを防ぐ

**実用上の制限:**

```typescript
// Prevent runaway responses
max_tokens: 150,  // ~100 words

// Brief responses
max_tokens: 50,   // ~35 words

// Longer content
max_tokens: 1000, // ~750 words
```

**コスト見積もり（概算）:**
- GPT-4o: 入力1Mトークンあたり5ドル、出力1Mトークンあたり15ドル
- GPT-3.5-turbo: 入力1Mトークンあたり0.50ドル、出力1Mトークンあたり1.50ドル

---

## 例 7: モデル比較

```typescript
// GPT-4o - Most capable
const gpt4Response = await client.chat.completions.create({
    model: 'gpt-4o',
    messages: [{ role: 'user', content: prompt }],
});

// GPT-3.5-turbo - Faster and cheaper
const gpt35Response = await client.chat.completions.create({
    model: 'gpt-3.5-turbo',
    messages: [{ role: 'user', content: prompt }],
});
```

**利用可能なモデル:**

| モデル | 最適な用途 | 速度 | コスト | コンテキストウィンドウ |
|-------|----------|-------|------|----------------|
| `gpt-4o` | 複雑なタスク、推論、精度 | 中程度 | $$$ | 128Kトークン |
| `gpt-4o-mini` | 性能とコストのバランス | 高速 | $$ | 128Kトークン |
| `gpt-3.5-turbo` | 単純なタスク、大量処理 | 非常に高速 | $ | 16Kトークン |

**適切なモデルの選び方:**
- **GPT-4oが適している場合:**
    - 複雑な推論が必要な場合
    - 高い精度が不可欠な場合
    - コードや技術的なコンテンツを扱う場合
    - 速度・コストよりも品質を重視する場合

- **GPT-4o-miniが適している場合:**
    - 低コストで良好なパフォーマンスが必要な場合
    - ほとんどの汎用タスク

- **GPT-3.5-turboが適している場合:**
    - 単純な分類や抽出
    - 大量かつ低複雑度のタスク
    - 速度が極めて重要な場合
    - 予算の制約がある場合

**プロのコツ:** 開発にはまずgpt-4oを使い、その後、より低コストなモデルがユースケースに適しているか評価してみよう。

---

## エラー処理

```typescript
try {
    await basicCompletion();
} catch (error) {
    const message = error instanceof Error ? error.message : String(error);
    console.error("Error:", message);
    if (message.includes('API key')) {
        console.error("\nMake sure to set your OPENAI_API_KEY in a .env file");
    }
}
```

**よくあるエラー:**
- `401 Unauthorized` - APIキーが無効または未設定
- `429 Too Many Requests` - レート制限超過
- `500 Internal Server Error` - OpenAIサービスの不具合
- `Context length exceeded` - 会話内のトークン数超過

**ベストプラクティス:**
- 非同期呼び出しには必ずtry-catchを使用する
- エラータイプを確認し、分かりやすいメッセージを表示する
- 一時的な障害に対するリトライロジックを実装する
- リミットエラーを避けるため、トークン使用量を監視する

---

## 重要なポイント

1. **ステートレスな特性:** モデルは記憶しない。毎回すべてのコンテキストを送信する。
2. **メッセージロール:** `system`（挙動）、`user`（入力）、`assistant`（AIの応答）
3. **Temperature:** 創造性を制御する（0 = 集中、2 = 創造的）
4. **ストリーミング:** リアルタイムアプリケーションにおけるUXの向上
5. **トークン管理:** コストと制限のため、使用量を監視する
6. **モデル選定:** タスクの複雑さと予算に基づいて選択する