# コンセプト：ストリーミングとレスポンス制御

## 概要

この例では、出力を制御しながら応答性の高いAIエージェントを構築するために不可欠な2つの手法、**レスポンスのストリーミング**と**トークン制限**について解説する。

## ストリーミングの問題

### 従来の（非ストリーミング）手法

```
User sends prompt
       ↓
   [Wait 10 seconds...]
       ↓
Complete response appears all at once
```

**問題点：**
- ユーザーエクスペリエンスの低下（待ち時間が長い）
- 進捗表示がない
- 不適切な応答を中断できない
- 応答が遅いと感じる

### ストリーミング手法（本例）

```
User sends prompt
       ↓
"Hoisting" (0.1s) → User sees first word!
       ↓
"is a" (0.2s) → More text appears
       ↓
"JavaScript" (0.3s) → Continuous feedback
       ↓
[Continues token by token...]
```

**メリット：**
- 即時フィードバック
- 進捗が可視化される
- 途中で中断可能
- インタラクティブに感じる

## ストリーミングの仕組み

### トークン単位の生成

LLMは内部的に1トークンずつ生成する。ストリーミングはこの仕組みを可視化する：

```
Internal LLM Process:
┌─────────────────────────────────────┐
│  Token 1: "Hoisting"                │
│  Token 2: "is"                      │
│  Token 3: "a"                       │
│  Token 4: "JavaScript"              │
│  Token 5: "mechanism"               │
│  ...                                │
└─────────────────────────────────────┘

Without Streaming:        With Streaming:
Wait for all tokens       Emit each token immediately
└─→ Buffer → Return      └─→ Callback → Display
```

### onTextChunk コールバック

```
┌────────────────────────────────────┐
│        Model Generation            │
└────────────┬───────────────────────┘
             │
    ┌────────┴─────────┐
    │  Each new token  │
    └────────┬─────────┘
             ↓
    ┌────────────────────┐
    │ onTextChunk(text)  │  ← Your callback
    └────────┬───────────┘
             ↓
    Your code processes it:
    • Display to user
    • Send over network
    • Log to file
    • Analyze content
```

## トークン制限：maxTokens

### なぜ出力を制限するのか？

制限がない場合、モデルは以下のような内容を生成する可能性がある：

```
User: "Explain hoisting"
Model: [Generates 10,000 words including:
        - Complete JavaScript history
        - Every edge case
        - Unrelated examples
        - Never stops...]
```

制限がある場合：

```
User: "Explain hoisting"
Model: [Generates ~1500 words
        - Core concept
        - Key examples
        - Stops at 2000 tokens]
```

### トークン予算管理

```
Context Window: 4096 tokens
├─ System Prompt: 200 tokens
├─ User Message: 100 tokens
├─ Response (maxTokens): 2000 tokens
└─ Remaining for history: 1796 tokens

Total used: 2300 tokens
Available: 1796 tokens for future conversation
```

### コスト vs 品質

```
Token Limit        Output Quality      Use Case
───────────       ───────────────     ─────────────────
100               Brief, may be cut   Quick answers
500               Concise but complete Short explanations
2000 (example)    Detailed            Full explanations
No limit          Risk of rambling    When length unknown
```

## リアルタイムアプリケーション

### パターン1：インタラクティブCLI

```
User: "Explain closures"
       ↓
Terminal: "A closure is a function..."
         (Appears word by word, like typing)
       ↓
User sees progress, knows it's working
```

### パターン2：Webアプリケーション

```
Browser                    Server
   │                         │
   ├─── Send prompt ────────→│
   │                         │
   │←── Chunk 1: "Closures"──┤
   │    (Display immediately) │
   │                         │
   │←── Chunk 2: "are"───────┤
   │    (Append to display)  │
   │                         │
   │←── Chunk 3: "functions"─┤
   │    (Keep appending...)  │
```

実装：
- サーバー送信イベント (SSE)
- WebSockets
- HTTPストリーミング

### パターン3：マルチコンシューマー

```
         onTextChunk(text)
                │
        ┌───────┼───────┐
        ↓       ↓       ↓
    Console  WebSocket  Log File
    Display  → Client   → Storage
```

## 性能特性

### レイテンシ vs スループット

```
Time to First Token (TTFT):
├─ Small model (1.7B): ~100ms
├─ Medium model (8B): ~200ms
└─ Large model (20B): ~500ms

Tokens Per Second:
├─ Small model: 50-80 tok/s
├─ Medium model: 20-35 tok/s
└─ Large model: 10-15 tok/s

User Experience:
TTFT < 500ms → Feels instant
Tok/s > 20 → Reads naturally
```

### リソースのトレードオフ

```
Model Size      Memory    Speed     Quality
──────────     ────────   ─────     ───────
1.7B           ~2GB       Fast      Good
8B             ~6GB       Medium    Better
20B            ~12GB      Slower    Best
```

## 高度な概念

### バッファリング戦略

**バッファなし（即時）**

```
Every token → callback → display
└─ Smoothest UX but more overhead
```

**ラインバッファ**

```
Accumulate until newline → flush
└─ Better for paragraph-based output
```

**タイムバッファ**

```
Accumulate for 50ms → flush batch
└─ Reduces callback frequency
```

### 早期停止

```
Generation in progress:
"The answer is clearly... wait, actually..."
                         ↑
                  onTextChunk detects issue
                         ↓
                   Stop generation
                         ↓
              "Let me reconsider"
```

活用例：
- トピック外の回答の検出
- セーフティフィルター
- 関連性の確認

### 段階的強化

```
Partial Response Analysis:
┌─────────────────────────────────┐
│ "To implement this feature..."  │
│                                 │
│ ← Already useful information   │
│                                 │
│ "...you'll need: 1) Node.js"    │
│                                 │
│ ← Can start acting on this     │
│                                 │
│ "2) Express framework"          │
└─────────────────────────────────┘

Agent can begin working before response completes!
```

## コンテキストサイズの把握

### 重要性

```
┌────────────────────────────────┐
│    Context Window (4096)       │
├────────────────────────────────┤
│ System Prompt       200 tokens │
│ Conversation History 1000      │
│ Current Prompt      100        │
│ Response Space      2796       │
└────────────────────────────────┘

If maxTokens > 2796:
└─→ Error or truncation!
```

### 動的調整

```
Available = contextSize - (prompt + history)

if (maxTokens > available) {
    maxTokens = available;
    // or clear old history
}
```

## エージェントアーキテクチャにおけるストリーミング

### シンプルなエージェント

```
User → LLM (streaming) → Display
       └─ onTextChunk shows progress
```

### マルチステップエージェント

```
Step 1: Plan (stream) → Show thinking
Step 2: Act (stream) → Show action
Step 3: Result (stream) → Show outcome
       └─ User sees agent's process
```

### 協調型エージェント

```
Agent A (streaming) ──┐
                      ├─→ Coordinator → User
Agent B (streaming) ──┘
       └─ Both stream simultaneously
```

## ベストプラクティス

### 1. 必ずmaxTokensを設定する

```
✓ Good:
session.prompt(query, { maxTokens: 2000 })

✗ Risky:
session.prompt(query)
└─ May use entire context!
```

### 2. 部分的な更新への対応

```
let fullResponse = '';
onTextChunk: (chunk) => {
    fullResponse += chunk;
    display(chunk);        // Show immediately
    logComplete = false;   // Mark incomplete
}
// After completion:
saveToDatabase(fullResponse);
```

### 3. フィードバックを提供する

```
onTextChunk: (chunk) => {
    if (firstChunk) {
        showLoadingDone();
        firstChunk = false;
    }
    appendToDisplay(chunk);
}
```

### 4. パフォーマンスを監視する

```
const startTime = Date.now();
let tokenCount = 0;

onTextChunk: (chunk) => {
    tokenCount += estimateTokens(chunk);
    const elapsed = (Date.now() - startTime) / 1000;
    const tokensPerSecond = tokenCount / elapsed;
    updateMetrics(tokensPerSecond);
}
```

## 重要なポイント

1. **ストリーミングでUXが向上**: ユーザーに進捗が即座に伝わる
2. **maxTokensでコストを制御**: 生成の暴走を防ぐ
3. **トークン単位の生成**: LLMは1トークンずつ生成する
4. **onTextChunkコールバック**: 生成プロセスへのフック
5. **コンテキスト認識が重要**: 利用可能な空き容量を監視する
6. **本番環境に不可欠**: リアルタイムシステムにはストリーミングが必要

## 比較

```
Feature           intro.ts    coding.ts (this)
────────────────  ─────────   ─────────────────
Streaming         ✗           ✓
Token limit       ✗           ✓ (2000)
Real-time output  ✗           ✓
Progress visible  ✗           ✓
User control      ✗           ✓
```

このパターンは、レスポンスが良くユーザーフレンドリーなAIエージェントインターフェースを構築するための基盤となる。
