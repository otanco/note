# コンセプト：AIエージェント向けReActパターン

## ReActとは？

**ReAct**（Reasoning + Acting）は、以下を組み合わせたフレームワークである：
- **Reasoning**：問題を段階的に考える
- **Acting**：ツールを用いてサブタスクを遂行する
- **Observing**：ツールの結果から学習する

これにより、複雑で多段階にわたる問題を確実に解決できるエージェントが構築できる。

## コアパターン

```
┌─────────────┐
│   Problem   │
└──────┬──────┘
       │
       ▼
┌─────────────────────────────────────┐
│          ReAct Loop                 │
│                                     │
│  ┌──────────────────────────────┐  │
│  │  1. THOUGHT                  │  │
│  │  "What do I need to do?"     │  │
│  └─────────────┬────────────────┘  │
│                ▼                    │
│  ┌──────────────────────────────┐  │
│  │  2. ACTION                   │  │
│  │  Call tool with parameters   │  │
│  └─────────────┬────────────────┘  │
│                ▼                    │
│  ┌──────────────────────────────┐  │
│  │  3. OBSERVATION              │  │
│  │  Receive tool result         │  │
│  └─────────────┬────────────────┘  │
│                │                    │
│                └──► Repeat or      │
│                     Final Answer   │
└─────────────────────────────────────┘
```

## ReActが重要な理由

### 従来のLLMが苦手とすること：
1. **複雑な計算** - 算術ミス
2. **多段階の問題** - 進捗を見失う
3. **ツールの利用** - いつ、どのように使うべきかが分からない
4. **判断の説明** - ブラックボックス的な推論

### ReActが解決する課題：
1. **信頼性の高い計算** - ツールに委譲
2. **構造化された進捗** - 明示的なステップ
3. **ツールのオーケストレーション** - いつ何を使うべきかを把握
4. **透明性の高い推論** - 可視化された思考プロセス

## 3つの構成要素

### 1. 思考（推論）

エージェントは以下について推論する：
- どのような情報が必要か
- どのツールを使うべきか
- 結果が妥当かどうか
- 次に何をすべきか

例：

```
Thought: I need to calculate 15 × 8 to find revenue
```

### 2. アクション（ツール利用）

エージェントは特定のパラメータを指定してツールを呼び出す：

例：

```
Action: multiply(15, 8)
```

### 3. 観察（学習）

エージェントはツールの結果を受け取り、解釈する：

例：

```
Observation: 120
```

## 完全な例

```
Problem: "If 15 items cost $8 each and 20 items cost $8 each, 
          what's the total revenue?"

Thought: First I need to calculate revenue from 15 items
Action: multiply(15, 8)
Observation: 120

Thought: Now I need revenue from 20 items
Action: multiply(20, 8)
Observation: 160

Thought: Now I add both revenues
Action: add(120, 160)
Observation: 280

Thought: I have the final answer
Answer: The total revenue is $280
```

## 主なメリット

### 1. 信頼性
- ツールは正確な結果を提供する
- 計算ミスがない
- 検証可能な計算

### 2. 透明性
- 各推論ステップを確認できる
- 意思決定を理解できる
- 容易にデバッグできる

### 3. 拡張性
- 複雑な問題に対応できる
- 扱いやすいステップに分解できる
- 必要に応じてツールを追加できる

### 4. 柔軟性
- あらゆるツールに対応
- 問題の複雑さに適応
- 必要に応じて自己修正する

## 他の手法との比較

### ゼロショットプロンプティング

```
User: "Calculate 15×8 + 20×8"
LLM: "The answer is 279"  ❌ Wrong!
```

**問題**: LLMが頭の中で計算し、誤りが生じる

### Chain-of-Thought

```
User: "Calculate 15×8 + 20×8"
LLM: "Let me think step by step:
     15×8 = 120
     20×8 = 160
     120+160 = 279"  ❌ Still wrong!
```

**問題**: 計算過程は示すが、依然として計算を誤る

### ReAct（本実装）

```
User: "Calculate 15×8 + 20×8"
Agent:
  Thought: Calculate 15×8
  Action: multiply(15, 8)
  Observation: 120
  
  Thought: Calculate 20×8
  Action: multiply(20, 8)
  Observation: 160
  
  Thought: Add results
  Action: add(120, 160)
  Observation: 280
  
  Answer: 280  ✅ Correct!
```

**成功**: ツールを使用し、正確な結果が得られる

## アーキテクチャ図

```
┌──────────────────────────────────────┐
│          User Question               │
└──────────────┬───────────────────────┘
               │
               ▼
┌──────────────────────────────────────┐
│      LLM with ReAct Prompt           │
│                                      │
│  "Think, Act, Observe pattern"       │
└──────┬───────────────────────────────┘
       │
       ├──► Generates: "Thought: ..."
       │
       ├──► Generates: "Action: tool(params)"
       │         │
       │         ▼
       │    ┌─────────────────┐
       │    │  Tool Executor  │
       │    │                 │
       │    │  - multiply()   │
       │    │  - add()        │
       │    │  - divide()     │
       │    │  - subtract()   │
       │    └─────────┬───────┘
       │              │
       │              ▼
       └───────── "Observation: result"
       │
       ├──► Next iteration or Final Answer
       │
       ▼
┌──────────────────────────────────────┐
│         Final Answer                 │
└──────────────────────────────────────┘
```

## 実装戦略

### 1. 明示的なパターン強制

LLMに構造に従わせる：

```typescript
systemPrompt: `CRITICAL: Follow this EXACT pattern:
Thought: [reasoning]
Action: [tool call]
Observation: [result]
...
Answer: [final answer]`
```

### 2. イテレーション制御

無限ループを防ぐ：

```typescript
maxIterations = 10  // Safety limit
```

### 3. ストリーミング出力

進捗をリアルタイムで表示する：

```typescript
onTextChunk: (chunk) => {
    process.stdout.write(chunk);
}
```

### 4. 回答検出

停止タイミングを見極める：

```typescript
const finalAnswer = response.match(/^\s*Answer:\s*(.+)$/im);
if (finalAnswer) {
    return finalAnswer[1].trim();  // Done!
}
```

## 実世界での応用

### 1. 数学・科学
- 複雑な計算
- 多段階の導出
- 単位換算

### 2. データ分析
- データベースへのクエリ
- 結果の処理
- レポートの作成

### 3. リサーチアシスタント
- 複数の情報源を検索
- 情報を統合
- 出典を明記

### 4. コーディングエージェント
- コードの読解
- テストの実行
- バグ修正
- リファクタリング

### 5. カスタマーサポート
- ナレッジベースへの照会
- 注文状況の確認
- 返金処理
- 問題のエスカレーション

## 制限事項と留意点

### 1. 反復コスト
思考・行動・観察の各サイクルでトークンと時間を要する。

**解決策**: 効率的なモデルを使用し、反復回数を制限する

### 2. ツールの品質
ReActの性能は、使用するツールの質に依存する。

**解決策**: 堅牢で十分にテストされたツールを構築する

### 3. プロンプトエンジニアリング
システムプロンプトは極めて明確である必要がある。

**解決策**: 徹底的にテストし、プロンプトを反復的に改善する

### 4. エラー処理
ツールが失敗したり、予期しない結果を返したりすることがある。

**解決策**: エラー処理とバリデーションを追加する

## 高度なパターン

### 自己修正

```
Thought: That result seems wrong
Action: verify(previous_result)
Observation: Error detected
Thought: Let me recalculate
Action: multiply(15, 8)  # Try again
```

### メタ推論

```
Thought: I've used 5 iterations, I should finish soon
Action: summarize_progress()
Observation: Still need to add final numbers
Thought: One more step should do it
```

### 動的なツール選択

```
Thought: This is a division problem
Action: divide(10, 2)  # Chooses right tool

Thought: Now I need to add
Action: add(5, 3)  # Switches tools
```

## 研究の経緯

ReActは以下で発表された：
> **"ReAct: Synergizing Reasoning and Acting in Language Models"**
> Yao et al., 2022
> 論文: https://arxiv.org/abs/2210.03629

重要な知見：推論のトレースとタスク固有のアクションを組み合わせることで、どちらか一方のみの場合よりも強力なエージェントが実現する。

## ReActを採用した最新フレームワーク

1. **LangChain** - ReAct搭載のAgentExecutor
2. **AutoGPT** - 自律的なタスク実行
3. **BabyAGI** - タスク管理システム
4. **GPT Engineer** - コード生成
5. **ChatGPT Plugins** - ツール活用型チャットボット

## なぜこのパターンを学ぶのか？

### 1. 現代のエージェントの基礎
ほぼすべての本番環境のエージェントシステムが、ReActや同様のパターンを採用している。

### 2. 理解可能なAI
ブラックボックス型モデルとは異なり、何が起きているのかを正確に把握できる。

### 3. 拡張性
新しいツールや機能を簡単に追加できる。

### 4. デバッグ可能
問題が発生した際、どこで、なぜ起きたのかを把握できる。

### 5. 本番環境対応
このパターンは、デモから実際のアプリケーションまでスケールする。

## まとめ

ReActは、LLMを以下のように変革する：
- **脆弱な計算機** → 信頼性の高い問題解決者
- **ブラックボックス** → 透明性の高い推論者
- **単発回答型** → 反復的な思考者
- **孤立したモデル** → ツール活用型エージェント

これは、言語モデルと、複雑なタスクを実際に確実に遂行できる自律型エージェントとをつなぐ架け橋である。

ツールレジストリが大規模になった場合は、各ReActイテレーションで表示されるツールを**事前フィルタリング**できる（例えば、模範フレーズに対する埋め込み類似度を用いるなど）。[例15：埋め込みによるツールルーティング](../15_tool-routing-embeddings/CONCEPT.md)を参照。
