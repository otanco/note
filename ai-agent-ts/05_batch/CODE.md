# コード解説：batch.ts

このファイルでは、個別のコンテキストシーケンスを用いて複数のLLMプロンプトを**並列実行**し、並行処理によってパフォーマンスを向上させる方法を示している。

## コードのステップバイステップ解説

### 1. インポートとセットアップ（1〜10行目）

```typescript
import {getLlama, LlamaChatSession} from "node-llama-cpp";
import path from "path";
import {fileURLToPath} from "url";

/**
 * Asynchronous execution improves performance in GAIA benchmarks,
 * multi-agent applications, and other high-throughput scenarios.
 */

const __dirname = path.dirname(fileURLToPath(import.meta.url));
```

- LLM連携用の標準的なインポート
- コメントでパフォーマンス上の利点を解説
- **GAIAベンチマーク**：AIエージェントの性能をテストするための標準規格
- 多数のリクエストを処理する必要があるマルチエージェントシステムに有用

### 2. モデルパスの設定（11〜16行目）

```typescript
const modelPath = path.join(
    __dirname,
    "../",
    "models",
    "DeepSeek-R1-0528-Qwen3-8B-Q6_K.gguf"
)
```

- **DeepSeek-R1**を使用：推論に最適化された8Bパラメータモデル
- **Q6_K量子化**：品質とサイズのバランス
- モデルは一度ロードされ、シーケンス間で共有される

### 3. Llamaの初期化とモデルのロード（18〜19行目）

```typescript
const llama = await getLlama();
const model = await llama.loadModel({modelPath});
```

- 標準的な初期化
- モデルは一度メモリにロードされる
- 複数のシーケンスで同時に使用される

### 4. 複数シーケンスを含むコンテキストの作成（20〜23行目）

```typescript
const context = await model.createContext({
    sequences: 2,
    batchSize: 1024 // The number of tokens that can be processed at once by the GPU.
});
```

**主要パラメータ：**

- **sequences: 2**: 2つの独立した会話シーケンスを作成する
  - 各シーケンスは独自の会話履歴を持つ
  - 両者は同一のモデルとコンテキストメモリプールを共有する
  - 並列処理が可能

- **batchSize: 1024**: GPUバッチあたりに処理される最大トークン数
  - 大きいほどGPU利用効率が向上する
  - 小さいほどメモリ使用量が抑えられる
  - 1024はほとんどのGPUにおいて適切なバランスである

### なぜ複数のシーケンスが必要なのか？

```
Single Sequence (Sequential)     Multiple Sequences (Parallel)
─────────────────────────       ──────────────────────────────
Process Prompt 1 → Response 1    Process Prompt 1 ──┐
Wait...                                              ├→ Both responses
Process Prompt 2 → Response 2    Process Prompt 2 ──┘   in parallel!

Total Time: T1 + T2              Total Time: max(T1, T2)
```

### 5. 個別のシーケンスの取得（25〜26行目）

```typescript
const sequence1 = context.getSequence();
const sequence2 = context.getSequence();
```

- コンテキストから2つの独立したシーケンスオブジェクトを取得する
- 各シーケンスは独自の状態を保持する
- 異なる会話に対して独立して使用できる

### 6. 個別のセッションの作成（28〜33行目）

```typescript
const session1 = new LlamaChatSession({
    contextSequence: sequence1
});
const session2 = new LlamaChatSession({
    contextSequence: sequence2
});
```

- シーケンスごとにチャットセッションを作成する
- 各セッションは独自の会話履歴を持つ
- セッションは完全に独立している
- この例ではシステムプロンプトは使用していない（追加可能）

### 7. 質問の定義（35〜36行目）

```typescript
const q1 = "Hi there, how are you?";
const q2 = "How much is 6+6?";
```

- 全く異なる2つの質問
- 同時に処理される
- タイプが異なる：対話型 vs. 計算型

### 8. Promise.allによる並列実行（38〜44行目）

```typescript
const [
    a1,
    a2
] = await Promise.all([
    session1.prompt(q1),
    session2.prompt(q2)
]);
```

**仕組み：**

1. `session1.prompt(q1)` は非同期で開始される
2. `session2.prompt(q2)` は非同期で開始される（#1を待機しない）
3. `Promise.all()` は両方の完了を待機する
4. 結果を配列 [response1, response2] として返す
5. `a1` と `a2` に分割して代入する

**主なメリット**: 両方のプロンプトが逐次的ではなく、同時に処理される！

### 9. 結果の表示（46〜50行目）

```typescript
console.log("User: " + q1);
console.log("AI: " + a1);

console.log("User: " + q2);
console.log("AI: " + a2);
```

- 両方の質問と回答のペアを出力する
- 並列処理であっても、結果は順序通りに表示される

## 解説する主要概念

### 1. 並列処理
以下の代わりに：

```typescript
// Sequential (slow)
const a1 = await session1.prompt(q1);  // Wait
const a2 = await session2.prompt(q2);  // Wait again
```

以下を使用します：

```typescript
// Parallel (fast)
const [a1, a2] = await Promise.all([
    session1.prompt(q1),
    session2.prompt(q2)
]);
```

### 2. コンテキストシーケンス
コンテキストには、複数の独立したシーケンスを保持できる：

```
┌─────────────────────────────────────┐
│          Context (Shared)           │
│  ┌───────────────────────────────┐  │
│  │  Model Weights (8B params)    │  │
│  └───────────────────────────────┘  │
│                                     │
│  ┌─────────────┐  ┌─────────────┐  │
│  │ Sequence 1  │  │ Sequence 2  │  │
│  │ "Hi there"  │  │ "6+6?"      │  │
│  │ History...  │  │ History...  │  │
│  └─────────────┘  └─────────────┘  │
└─────────────────────────────────────┘
```

## 性能比較

### 逐次実行

```
Request 1: 2 seconds
Request 2: 2 seconds
Total: 4 seconds
```

### 並列実行（本例）

```
Request 1: 2 seconds ──┐
Request 2: 2 seconds ──┤ Both running
Total: ~2 seconds      └─ simultaneously
```

**高速化**: 2つのシーケンスで約2倍、シーケンス数が増えるほどスケールする。

## ユースケース

### 1. マルチユーザーアプリケーション

```typescript
// Handle multiple users simultaneously
const [user1Response, user2Response, user3Response] = await Promise.all([
    session1.prompt(user1Query),
    session2.prompt(user2Query),
    session3.prompt(user3Query)
]);
```

### 2. マルチエージェントシステム

```typescript
// Multiple agents working on different tasks
const [
    plannerResponse,
    analyzerResponse,
    executorResponse
] = await Promise.all([
    plannerSession.prompt("Plan the task"),
    analyzerSession.prompt("Analyze the data"),
    executorSession.prompt("Execute step 1")
]);
```

### 3. ベンチマーク

```typescript
// Test multiple prompts for evaluation
const results = await Promise.all(
    testPrompts.map(prompt => session.prompt(prompt))
);
```

### 4. A/Bテスト

```typescript
// Test different system prompts
const [responseA, responseB] = await Promise.all([
    sessionWithPromptA.prompt(query),
    sessionWithPromptB.prompt(query)
]);
```

## リソースに関する考慮事項

### メモリ使用量
各シーケンスで以下のメモリが必要となる：
- 会話履歴
- 中間計算
- KVキャッシュ（Transformerアテンション用のキーバリューキャッシュ）

**目安**：シーケンス数が多いほど＝より多くのメモリが必要となる。

### GPU利用率
- **単一シーケンス**：GPUが十分に活用されない場合がある
- **複数シーケンス**：GPU利用率が向上する
- **シーケンス数が多すぎる**：VRAMを超過し、速度低下を招く可能性がある

### 最適なシーケンス数
以下に依存する：
- 利用可能なVRAM
- モデルサイズ
- コンテキスト長
- バッチサイズ

**目安**：コンシューマー向けGPUでは2～8シーケンス

## 制限事項と考慮事項

### 1. 共有コンテキストの制限
すべてのシーケンスが同一のコンテキストメモリプールを共有する：

```
Total context size: 8192 tokens
Sequence 1: 4096 tokens
Sequence 2: 4096 tokens
Maximum distribution!
```

### 2. CPUにおける真の並列処理ではない
CPU専用システムでは、シーケンスはインターリーブされ、真の並列処理にはならない。それでも、全体的なスループットは向上する。

### 3. モデル読み込みのオーバーヘッド
モデルは一度読み込まれて共有されるため、効率的である。ただし、初回読み込みには依然として時間がかかる。

## AIエージェントにおいてこれが重要な理由

### 本番環境での効率性
実際のエージェントシステムでは、以下が求められる：
- 複数のリクエストを並行して処理すること
- ユーザーに迅速に応答すること
- ハードウェアを効率的に活用すること

### マルチエージェントアーキテクチャ
複雑なエージェントシステムでは、多くの場合以下のような構成となる：
- **プランナーエージェント**：戦略を立案する
- **エグゼキュータエージェント**：アクションを実行する
- **クリティックエージェント**：結果を評価する

これらは、個別のシーケンスを用いて並列に実行できる。

### スケーラビリティ
このパターンは、以下を実現する基盤となる：
- 複数ユーザー向けのWebサービス
- データのバッチ処理
- 分散型エージェントシステム

## ベストプラクティス

1. **シーケンスをワークロードに合わせる**: 必要以上の数を作成しない
2. **メモリ使用量を監視する**: 各シーケンスがVRAMを消費する
3. **適切なバッチサイズを使用する**: 速度とメモリのバランスを取る
4. **リソースをクリーンアップする**: 終了時には必ず破棄する
5. **エラーを処理する**: Promise.allをtry-catchで囲む

## 期待される出力

このスクリプトを実行すると、以下のような出力が得られるはずである：

```
User: Hi there, how are you?
AI: Hello! I'm doing well, thank you for asking...

User: How much is 6+6?
AI: 12
```

どちらのレスポンスも同時に処理されたため、素早く表示される！
