# コンセプト：並列処理とパフォーマンス最適化

## 概要

この例では、個別のコンテキストシーケンスを用いて複数のLLMリクエストを**並行実行**する手法を紹介する。これは、スケーラブルなAIエージェントシステムを構築する上で不可欠な技術である。

## パフォーマンスの問題

### 逐次処理（低速）

従来の手法では、1つのリクエストを順番に処理する：

```
Request 1 ────────→ Response 1 (2s)
                        ↓
                    Request 2 ────────→ Response 2 (2s)
                                            ↓
                                        Total: 4 seconds
```

### 並列処理（高速）

この例では、複数のリクエストを同時に処理する：

```
Request 1 ────────→ Response 1 (2s) ──┐
                                       ├→ Total: 2 seconds
Request 2 ────────→ Response 2 (2s) ──┘
     (Both running at the same time)
```

**パフォーマンス向上：2倍高速化！**

## コアコンセプト：コンテキストシーケンス

### 単一シーケンス vs. 複数シーケンス

```
┌────────────────────────────────────────────────┐
│              Model (Loaded Once)               │
├────────────────────────────────────────────────┤
│                   Context                      │
│  ┌──────────────┐          ┌──────────────┐   │
│  │  Sequence 1  │          │  Sequence 2  │   │
│  │              │          │              │   │
│  │ Conversation │          │ Conversation │   │
│  │  History A   │          │  History B   │   │
│  └──────────────┘          └──────────────┘   │
└────────────────────────────────────────────────┘
```

**重要なポイント：**
- モデルの重みは共有される（メモリ効率が良い）
- 各シーケンスは独立した履歴を持つ
- シーケンスは並列に処理可能
- いずれも同一の基盤モデルを使用する

## 並列処理の仕組み

### Promise.all パターン

JavaScriptの`Promise.all()`により、並行実行が可能になる：

```
Sequential:
────────────────────────────────────
await fn1();  // Wait 2s
await fn2();  // Wait 2s more
Total: 4s

Parallel:
────────────────────────────────────
await Promise.all([
    fn1(),    // Start immediately
    fn2()     // Start immediately (don't wait!)
]);
Total: 2s (whichever finishes last)
```

### 実行タイムライン

```
Time →  0s      1s      2s      3s      4s
        │       │       │       │       │
Seq 1:  ├───────Processing───────┤
        │                        └─ Response 1
        │
Seq 2:  ├───────Processing───────┤
                                 └─ Response 2
                                 
        Both complete at ~2s instead of 4s!
```

## GPUバッチ処理

### バッチ処理が重要な理由

最新のGPUは、複数の処理を効率的に実行する：

```
Without Batching (Inefficient)
──────────────────────────────
GPU: [Token 1] ... wait ...
GPU: [Token 2] ... wait ...
GPU: [Token 3] ... wait ...
     └─ GPU underutilized

With Batching (Efficient)
─────────────────────────
GPU: [Tokens 1-1024]  ← Full batch
     └─ GPU fully utilized!
```

**batchSizeパラメータ**: 一度に処理するトークン数を制御する。

### トレードオフ

```
Small Batch (e.g., 128)     Large Batch (e.g., 2048)
───────────────────────     ────────────────────────
✓ Lower memory              ✓ Better GPU utilization
✓ More flexible             ✓ Faster throughput
✗ Slower throughput         ✗ Higher memory usage
✗ GPU underutilized         ✗ May exceed VRAM
```

**最適な値**: 一般的なGPUでは通常512～1024。

## アーキテクチャパターン

### パターン1：マルチユーザーサービス

```
┌─────────┐  ┌─────────┐  ┌─────────┐
│ User A  │  │ User B  │  │ User C  │
└────┬────┘  └────┬────┘  └────┬────┘
     │            │            │
     └────────────┼────────────┘
                  ↓
         ┌────────────────┐
         │  Load Balancer │
         └────────────────┘
                  ↓
     ┌────────────┼────────────┐
     ↓            ↓            ↓
┌─────────┐  ┌─────────┐  ┌─────────┐
│  Seq 1  │  │  Seq 2  │  │  Seq 3  │
└─────────┘  └─────────┘  └─────────┘
     └────────────┼────────────┘
                  ↓
         ┌────────────────┐
         │  Shared Model  │
         └────────────────┘
```

### パターン2：マルチエージェントシステム

```
         ┌──────────────┐
         │     Task     │
         └──────┬───────┘
                │
       ┌────────┼────────┐
       ↓        ↓        ↓
  ┌────────┐ ┌──────┐ ┌──────────┐
  │Planner │ │Critic│ │ Executor │
  │ Agent  │ │Agent │ │  Agent   │
  └───┬────┘ └──┬───┘ └────┬─────┘
      │         │          │
      └─────────┼──────────┘
                ↓
       (All run in parallel)
```

### パターン3：パイプライン処理

```
Input Queue: [Task1, Task2, Task3, ...]
                    ↓
            ┌───────────────┐
            │  Dispatcher   │
            └───────────────┘
                    ↓
        ┌───────────┼───────────┐
        ↓           ↓           ↓
    Sequence 1  Sequence 2  Sequence 3
        ↓           ↓           ↓
        └───────────┼───────────┘
                    ↓
            Output: [R1, R2, R3]
```

## リソース管理

### メモリ割り当て

各シーケンスはメモリを消費する：

```
┌──────────────────────────────────┐
│        Total VRAM: 8GB           │
├──────────────────────────────────┤
│  Model Weights:        4.0 GB    │
│  Context Base:         1.0 GB    │
│  Sequence 1 (KV Cache): 0.8 GB   │
│  Sequence 2 (KV Cache): 0.8 GB   │
│  Sequence 3 (KV Cache): 0.8 GB   │
│  Overhead:             0.6 GB    │
├──────────────────────────────────┤
│  Total Used:           8.0 GB    │
│  Remaining:            0.0 GB    │
└──────────────────────────────────┘
        Maximum capacity!
```

**数式**:

```
Required VRAM = Model + Context + (NumSequences × KVCache)
```

### 最適なシーケンス数の特定

```
Too Few (1-2)              Optimal (4-8)           Too Many (16+)
─────────────              ─────────────           ──────────────
GPU underutilized          Balanced use            Memory overflow
↓                          ↓                       ↓
Slow throughput            Best performance        Thrashing/crashes
```

**システムのテスト**:
1. まずは2つのシーケンスから始める
2. VRAM使用量を監視する
3. パフォーマンスが頭打ちになるまで増やす
4. メモリ問題が発生した場合は減らす

## 実世界のシナリオ

### シナリオ1：チャットボットサービス

```
Challenge: 100 users, each waiting 2s per response
Sequential: 100 × 2s = 200s (3.3 minutes!)
Parallel (10 seq): 10 batches × 2s = 20s
                   10x speedup!
```

### シナリオ2：バッチ分析

```
Task: Analyze 1000 documents
Sequential: 1000 × 3s = 50 minutes
Parallel (8 seq): 125 batches × 3s = 6.25 minutes
                  8x speedup!
```

### シナリオ3：マルチエージェント連携

```
Agents: Planner, Analyzer, Executor (all needed)
Sequential: Wait for each → Slow pipeline
Parallel: All work together → Fast decision-making
```

## 制限事項と留意点

### 1. コンテキスト容量の共有

```
Problem: Sequences share total context space
───────────────────────────────────────────
Total context: 4096 tokens
2 sequences: Each gets ~2048 tokens max
4 sequences: Each gets ~1024 tokens max

More sequences = Less history per sequence!
```

### 2. CPU vs GPUの並列処理

```
With GPU:                    CPU Only:
True parallel processing     Interleaved processing
Multiple CUDA streams        Single thread context-switching
                            (Still helps throughput!)
```

### 3. 必ずしも高速とは限らない

```
When parallel helps:         When it doesn't:
• Independent requests       • Dependent requests (must wait)
• I/O-bound operations      • Very short prompts (overhead)
• Multiple users            • Single sequential conversation
```

## ベストプラクティス

### 1. 独立性を考慮した設計

```
✓ Good: Separate user conversations
✓ Good: Independent analysis tasks
✗ Bad: Sequential reasoning steps (use ReAct instead)
```

### 2. リソースの監視

```
Track:
• VRAM usage per sequence
• Processing time per request
• Queue depths
• Error rates
```

### 3. グレースフルデグラデーションの実装

```
if (vramExceeded) {
    reduceSequenceCount();
    // or queue requests instead
}
```

### 4. エラーを適切に処理する

```typescript
try {
    const results = await Promise.all([...]);
} catch (error) {
    // One failure doesn't crash all sequences
    handlePartialResults();
}
```

## 比較：パフォーマンスの推移

```
Stage              Requests/Min    Pattern
─────────────────  ─────────────   ───────────────
1. Basic (intro)        30          Sequential
2. Batch (this)        120          4 sequences
3. Load balanced       240          8 sequences + queue
4. Distributed        1000+         Multiple machines
```

## 重要なポイント

1. 本番環境のAIエージェントシステムでは**並列処理が不可欠**である
2. **シーケンスはモデルを共有する**が、独立した状態を保持する
3. **Promise.all**によりJavaScriptの並行実行が可能になる
4. **バッチサイズ**はGPUの利用率とスループットに影響する
5. **メモリが限界** — シーケンスが増えるほどより多くのVRAMが必要になる
6. **魔法ではない** — 独立したタスクにおいてのみ有効である

## 実践式

```
Speedup = min(
    Number_of_Sequences,
    Available_VRAM / Memory_Per_Sequence,
    GPU_Compute_Limit
)
```

通常：適切に設計されたシステムでは2〜10倍の高速化が実現する。

この手法は、実世界のワークロードを効率的に処理できるスケーラブルなエージェントアーキテクチャを構築する上での基盤となる。
