# コード解説: coding.ts

このファイルでは、トークン制限とリアルタイム出力を用いた**レスポンスのストリーミング**を実演し、LLMがテキストを生成する過程で即座にフィードバックを得る方法を示す。

## ステップバイステップのコード解説

### 1. インポートとセットアップ（1〜8行目）

```typescript
import {
    getLlama,
    HarmonyChatWrapper,
    LlamaChatSession,
} from "node-llama-cpp";
import {fileURLToPath} from "url";
import path from "path";

const __dirname = path.dirname(fileURLToPath(import.meta.url));
```

- LLM連携の標準的なセットアップ
- **HarmonyChatWrapper**: Harmonyフォーマット（詳細は後述）を使用するモデル向けのチャット形式ラッパー

### 2. Harmonyチャットフォーマットの理解

#### Harmonyとは？
Harmonyは、OpenAIがgpt-ossモデル向けに設計した、マルチロールのチャットインタラクションに用いられる構造化メッセージフォーマットである。単なるプロンプト形式ではなく、特に複雑な推論やツール利用において、モデルがどのように出力を構造化すべきかという考え方を根本から見直したものである。

#### Harmonyフォーマットの構造

このフォーマットでは、特殊なトークンと構文を用いて、`system`、`developer`、`user`、`assistant`、`tool`といったロールや、出力「チャネル」（`analysis`、`commentary`、`final`）を定義する。これにより、モデルは内部的に推論を行い、ツールを呼び出し、ユーザー向けの整った応答を生成することが可能になる。

**基本的なメッセージ構造：**

```
<|start|>ROLE<|message|>CONTENT<|end|>
<|start|>assistant<|channel|>CHANNEL<|message|>CONTENT<|end|>
```

**階層順の5つのロール**（system > developer > user > assistant > tool）：

1. **system**: グローバルなアイデンティティ、ガードレール、およびモデル設定
2. **developer**: プロダクトポリシーおよびスタイル指示（一般的に「システムプロンプト」と呼ばれるもの）
3. **user**: ユーザーからのメッセージおよびクエリ
4. **assistant**: モデルの応答
5. **tool**: ツール実行結果

**3つの出力チャネル：**

1. **analysis**: ユーザーには表示されない非公開の思考連鎖による推論
2. **commentary**: ツール呼び出しの前文および処理の進捗報告
3. **final**: ユーザー向けの整った応答

**Harmonyの動作例：**

```
<|start|>system<|message|>You are a helpful assistant.<|end|>
<|start|>developer<|message|>Always be concise.<|end|>
<|start|>user<|message|>What time is it?<|end|>
<|start|>assistant<|channel|>commentary<|message|>{"tool_use": {"name": "get_current_time", "arguments": {}}}<|end|>
<|start|>tool<|message|>{"time": "2025-10-25T13:47:00Z"}<|end|>
<|start|>assistant<|channel|>final<|message|>The current time is 1:47 PM UTC.<|end|>
```

#### なぜHarmonyを使うのか？

Harmonyは、モデルの思考プロセス、実行されるアクション、そして最終的にユーザーに提供される内容を分離する。これにより、よりクリーンなツール利用、UIにおけるより安全なデフォルト設定、そして優れたオブザーバビリティが実現する。翻訳の例を挙げると：

- `final`チャネルにより、解説ではなく翻訳のみが得られるようになる。
- 構造化フォーマットにより、モデルがより確実に指示に従えるようになる。
- ロール階層により、指示の競合が防止される。

**重要な注意点**: Harmonyの出力を正しく生成するには、モデルに対して専用の学習またはファインチューニングを行う必要がある。このフォーマットを任意のモデルにそのまま適用することはできない。Apertusや、Harmony向けに明示的に学習されていないその他のモデルでは、この構造によって混乱が生じる可能性があるが、node-llama-cppのHarmonyChatWrapperが必要なフォーマット処理を自動的に行う。

### 3. モデルの読み込み（10〜18行目）

```typescript
const llama = await getLlama();
const model = await llama.loadModel({
    modelPath: path.join(
        __dirname,
        "../",
        "models",
        "hf_giladgd_gpt-oss-20b.MXFP4.gguf"
    )
});
```

- **gpt-oss-20b**を使用：200億パラメータのモデル
- **MXFP4**：サイズ削減のための混合精度4ビット量子化
- モデルが大きいほど = コード解説の質が向上する

### 4. コンテキストとセッションの作成（19〜22行目）

```typescript
const context = await model.createContext();
const session = new LlamaChatSession({
    chatWrapper: new HarmonyChatWrapper(),
    contextSequence: context.getSequence(),
});
```

システムプロンプトなしの基本的なセッション設定。

### 5. 質問の定義（24行目）

```typescript
const q1 = `What is hoisting in JavaScript? Explain with examples.`;
```

詳細な解説を要するプログラミングに関する技術的な質問。

### 6. コンテキストサイズの表示（26行目）

```typescript
console.log('context.contextSize', context.contextSize)
```

- 最大コンテキストウィンドウサイズを表示
- 記憶の制限を把握するのに役立つ
- デバッグに有用

### 7. プロンプトのストリーミング実行（28〜36行目）

```typescript
const a1 = await session.prompt(q1, {
    // Tip: let the lib choose or cap reasonably; using the whole context size can be wasteful
    maxTokens: 2000,

    // Fires as soon as the first characters arrive
    onTextChunk: (text) => {
        process.stdout.write(text); // optional: live print
    },
});
```

**主要パラメータ：**

**maxTokens: 2000**
- 応答長を2000トークン（約1500単語）に制限する
- 生成の暴走を防ぐ
- 時間と計算量を削減する
- 制限なし：モデルがコンテキスト全体を使用

**onTextChunk コールバック**
- **トークンが生成されるたびに**実行される
- 生成されるテキストを逐次受け取る
- `process.stdout.write()`: 改行なしで出力する
- リアルタイムで「タイピング」感を演出する

### ストリーミングの仕組み

```
Without streaming:
User → [Wait 10 seconds...] → Complete response appears

With streaming:
User → [Token 1] → [Token 2] → [Token 3] → ... → Complete
       "What"      "is"        "hoisting"
       (Immediate feedback!)
```

### 8. 最終回答の表示（38行目）

```typescript
console.log("\n\nFinal answer:\n", a1);
```

- 応答全体を再度出力する
- ログ記録や検証に有用
- ストリーミング後に全文を表示する

### 9. クリーンアップ（41～44行目）

```typescript
session.dispose()
context.dispose()
model.dispose()
llama.dispose()
```

標準的なリソースクリーンアップ。

## 解説する主要概念

### 1. ストリーミング応答

**ストリーミングが重要な理由：**
- **UXの向上**: ユーザーに進捗が即座に伝わる
- **早期終了**: 応答が脱線した場合に停止できる
- **体感速度**: 待機するよりも速く感じられる
- **デバッグ**: 生成内容をリアルタイムで確認できる

**比較：**

```
Non-streaming:           Streaming:
═══════════════         ═══════════════
Request sent            Request sent
[10s wait...]           "What" (0.1s)
Complete response       "is" (0.2s)
                        "hoisting" (0.3s)
                        ... continues
                        (Same total time, better experience!)
```

### 2. トークン制限

**maxTokensで生成長を制御する：**

```
No limit:               With limit (2000):
─────────             ─────────────────
May generate forever   Stops at 2000 tokens
Uses entire context    Saves computation
Unpredictable cost     Predictable cost
```

**トークンの目安：**
- 1トークン ≈ 0.75単語（英語）
- 2000トークン ≈ 1500単語
- 詳細な解説4〜5段落分

### 3. リアルタイムフィードバックのパターン

`onTextChunk` コールバックで以下が可能になる：

```typescript
onTextChunk: (text) => {
    // Do anything with each chunk:
    process.stdout.write(text);      // Console output
    // socket.emit('chunk', text);   // WebSocket to client
    // buffer += text;               // Accumulate for processing
    // analyzePartial(text);         // Real-time analysis
}
```

### 4. コンテキストサイズの把握

```typescript
console.log('context.contextSize', context.contextSize)
```

モデルの記憶容量：
- 小規模モデル：2048～4096トークン
- 中規模モデル：8192～16384トークン
- 大規模モデル：32768トークン以上

**重要な理由：**

```
Context Size: 4096 tokens
Prompt: 100 tokens
Max response: 2000 tokens
History: Up to 1996 tokens
```

## ユースケース

### 1. コード解説（本例）

```typescript
prompt: "Explain hoisting in JavaScript"
→ Streams detailed explanation with examples
```

### 2. 長文コンテンツ生成

```typescript
prompt: "Write a blog post about AI agents"
maxTokens: 3000
→ Streams article as it's written
```

### 3. インタラクティブな個別指導

```typescript
// User sees explanation being built
prompt: "Teach me about closures"
onTextChunk: (text) => displayToUser(text)
```

### 4. Webアプリケーション

```typescript
// Server-Sent Events or WebSocket
onTextChunk: (text) => {
    websocket.send(text);  // Send to browser
}
```

## パフォーマンス上の考慮事項

### トークン生成速度

以下に依存する：
- **モデルサイズ**：大きいほど1トークンあたりの処理速度が低下する
- **ハードウェア**：GPU > CPU
- **量子化**：ビット数が少ないほど高速になる
- **コンテキスト長**：長いほど処理速度が低下する

**一般的な速度：**

```
Model Size    GPU (RTX 4090)    CPU (M2 Max)
──────────    ──────────────    ────────────
1.7B          50-80 tok/s       15-25 tok/s
8B            20-35 tok/s       5-10 tok/s
20B           10-15 tok/s       2-4 tok/s
```

### maxTokensを使用するタイミング

```
✓ Use maxTokens when:
  • Response length is predictable
  • You want to save computation
  • Testing/debugging
  • API rate limiting

✗ Don't limit when:
  • Need complete answer
  • Length varies greatly
  • Using stop sequences instead
```

## 高度なストリーミングパターン

### パターン1：段階的強化

```typescript
let buffer = '';
onTextChunk: (text) => {
    buffer += text;
    if (buffer.includes('\n\n')) {
        // Complete paragraph ready
        processParagraph(buffer);
        buffer = '';
    }
}
```

### パターン2：早期停止

```typescript
let isRelevant = true;
onTextChunk: (text) => {
    if (text.includes('irrelevant_keyword')) {
        isRelevant = false;
        // Stop generation (would need additional API)
    }
}
```

### パターン3：マルチコンシューマー

```typescript
onTextChunk: (text) => {
    console.log(text);           // Console
    logFile.write(text);         // File
    websocket.send(text);        // Client
    analyzer.process(text);      // Analysis
}
```

## 期待される出力

実行すると、以下のように表示されます：
1. コンテキストサイズがログに記録される（例：「context.contextSize 32768」）
2. ストリーミング応答がトークン単位で表示される
3. 最終的な回答が再度出力される

出力フローの例：

```
context.contextSize 32768
Hoisting is a JavaScript mechanism where variables and function 
declarations are moved to the top of their scope before code 
execution. For example:

console.log(x); // undefined (not an error!)
var x = 5;

This works because...
[continues streaming...]

Final answer:
[Complete response printed again]
```

## AIエージェントにおいてこれが重要な理由

### ユーザーエクスペリエンス
- リアルタイムエージェントはよりレスポンスが良く感じられる
- 方向性がずれた場合にユーザーが割り込める
- 対話型インターフェースに適している

### リソース管理
- トークン制限により生成の暴走を防ぐ
- コストと所要時間が予測可能
- 負荷の高い処理を早期にキャンセルできる

### 統合パターン
- Web UIでは「入力中」エフェクトが表示される
- CLIでは出力が段階的に表示される
- APIではクライアントへ効率的にストリーミングされる

このパターンは、ユーザーエクスペリエンスとリソース制御が重要となる本番環境のエージェントシステムにおいて不可欠である。
