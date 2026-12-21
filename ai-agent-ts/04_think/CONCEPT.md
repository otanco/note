# コンセプト：推論・問題解決エージェント

## 概要

この例では、分析的思考と定量的な問題解決が可能な**推論エージェント**としてLLMを構成する方法を示す。単純なテキスト生成と複雑な認知タスクをつなぐ架け橋を提示する。

## 推論エージェントとは？

**推論エージェント**とは、綿密なシステムプロンプト設計により、論理的分析、数学的計算、および多段階の問題解決を行うように構成されたLLMのことである。

### 人間への例え

```
Regular Chat                    Reasoning Agent
─────────────                  ──────────────────
"Can you help me?"            "I am a mathematician.
"Sure! What do you need?"     I analyze problems methodically
                              and compute exact answers."
```

## 推論の課題

### LLMにとって推論が困難な理由

LLMはテキスト予測を学習しており、明示的な推論を学習しているわけではない：

```
┌───────────────────────────────────────┐
│  LLM Training                         │
│  "Predict next word in text"         │
│                                       │
│  NOT explicitly trained for:         │
│  • Step-by-step logic                │
│  • Arithmetic computation            │
│  • Tracking multiple variables       │
│  • Systematic problem decomposition  │
└───────────────────────────────────────┘
```

しかし、学習データから推論パターンを学習し、システムプロンプトによる誘導を受けることは可能である。

## システムプロンプトによる推論

### 構成パターン

```
┌─────────────────────────────────────────┐
│  System Prompt Components              │
├─────────────────────────────────────────┤
│  1. Role: "Expert reasoner"            │
│  2. Task: "Analyze and solve problems" │
│  3. Method: "Compute exact answers"    │
│  4. Output: "Single numeric value"     │
└─────────────────────────────────────────┘
         ↓
   Reasoning Behavior
```

### 推論タスクの種類

**定量的推論（本例）：**

```
Problem → Count entities → Calculate → Convert units → Answer
```

**論理的推論：**

```
Premises → Apply rules → Deduce conclusions → Answer
```

**分析的推論：**

```
Data → Identify patterns → Form hypothesis → Conclude
```

## LLMがどのように「推論」するか

### パターンマッチング vs. 真の推論

LLMは人間のように推論はしないが、以下のことができる：

```
┌─────────────────────────────────────────────┐
│  What LLMs Actually Do                      │
│                                             │
│  1. Pattern Recognition                     │
│     "This looks like a counting problem"    │
│                                             │
│  2. Template Application                    │
│     "Similar problems follow this pattern"  │
│                                             │
│  3. Statistical Inference                   │
│     "These numbers likely combine this way" │
│                                             │
│  4. Learned Procedures                      │
│     "I've seen this type of calculation"    │
└─────────────────────────────────────────────┘
```

### 推論プロセス

```
Input: Complex Word Problem
         ↓
    ┌────────────┐
    │   Parse    │  Identify entities and relationships
    └────────────┘
         ↓
    ┌────────────┐
    │  Decompose │  Break into sub-problems
    └────────────┘
         ↓
    ┌────────────┐
    │  Calculate │  Apply arithmetic operations
    └────────────┘
         ↓
    ┌────────────┐
    │  Synthesize│  Combine results
    └────────────┘
         ↓
     Final Answer
```

## 問題の複雑性階層

### 推論難易度のレベル

```
Easy                                        Hard
│                                             │
│  Simple    Multi-step   Nested    Implicit │
│  Arithmetic  Logic    Conditions  Reasoning│
│                                             │
└─────────────────────────────────────────────┘

Examples:
Easy:    "What is 5 + 3?"
Medium:  "If 3 apples cost $2 each, what's the total?"
Hard:    "Count family members with complex relationships"
```

### この例の複雑性

ジャガイモの問題は**極めて複雑**である：

```
┌─────────────────────────────────────────┐
│  Complexity Factors                     │
├─────────────────────────────────────────┤
│  ✓ Multiple entities (15+ people)      │
│  ✓ Relationship reasoning (family tree)│
│  ✓ Conditional logic (if married then..)│
│  ✓ Negative conditions (deceased people)│
│  ✓ Special cases (dietary restrictions)│
│  ✓ Multiple calculations                │
│  ✓ Unit conversions                     │
└─────────────────────────────────────────┘
```

## 純粋なLLM推論の限界

### このアプローチに問題がある理由

```
┌────────────────────────────────────┐
│  Problem: No External Tools        │
│                                    │
│  LLM must hold everything in       │
│  "mental" context:                 │
│  • All entity counts               │
│  • Intermediate calculations       │
│  • Conversion factors              │
│  • Final arithmetic                │
│                                    │
│  Result: Prone to errors           │
└────────────────────────────────────┘
```

### よくある失敗パターン

**1. エラーのカウント：**

```
Problem: "Count 15 people with complex relationships"
LLM: "14" or "16" (off by one)
```

**2. 計算ミス：**

```
Problem: "11 adults × 1.5 + 3 kids × 0.5"
LLM: May get intermediate steps wrong
```

**3. コンテキストの喪失：**

```
Problem: Multi-step with many facts
LLM: Forgets earlier information
```

## 推論の改善：進化の道筋

### レベル1：純粋なプロンプティング（本例）

```
User → LLM → Answer
       ↑
   System Prompt
```

**制限事項：**
- すべてLLM内部での推論
- 検証なし
- ツールなし
- プロセスが非公開

### レベル2：Chain-of-Thought

```
User → LLM → Show Work → Answer
       ↑
   "Explain your reasoning"
```

**改善点：**
- 推論ステップが可視化される
- 一部のエラーを検出できる
- 依然としてツールはない

### レベル3：ツール拡張（simple-agent）

```
User → LLM ⟷ Tools → Answer
       ↑    (Calculator)
   System Prompt
```

**改善点：**
- 外部計算
- エラーの削減
- 検証可能なステップ

### レベル4：ReActパターン（react-agent）

```
User → LLM → Think → Act → Observe
       ↑      ↓      ↓      ↓
   System  Reason  Tool   Result
   Prompt         Use
       ↑           ↓       ↓
       └───────────Iterate──┘
```

**最適なアプローチ：**
- 明示的な推論ループ
- 各ステップでのツール利用
- 自己修正が可能

## 推論のためのシステムプロンプト設計

### 主要要素

**1. 役割定義：**

```
"You are an expert logical and quantitative reasoner"
```

思考の枠組みを設定する。

**2. タスク仕様：**

```
"Analyze real-world word problems involving..."
```

問題領域を定義する。

**3. 出力形式：**

```
"Return the correct final number as a single value"
```

応答構造を制御する。

### デザインパターン

**パターンA：直接回答（本例）**

```
Prompt: [Problem]
Output: [Number]
```

長所：簡潔、高速
短所：推論過程が見えない

**パターンB：過程の提示**

```
Prompt: [Problem] "Show your steps"
Output: Step 1: ... Step 2: ... Answer: [Number]
```

長所：透明性が高く、デバッグ可能
短所：時間がかかる、依然としてエラーが発生する可能性がある

**パターンC：自己検証**

```
Prompt: [Problem] "Solve, then verify"
Output: Solution + Verification + Final Answer
```

長所：より信頼性が高い
短所：処理が遅い、トークン消費量が多い

## 実世界での応用例

### 推論エージェントの活用事例

**1. データ分析：**

```
Input: Dataset summary
Task: Compute statistics, identify trends
Output: Numerical insights
```

**2. 計画：**

```
Input: Goal + constraints
Task: Reason about optimal sequence
Output: Action plan
```

**3. 意思決定支援：**

```
Input: Options + criteria
Task: Evaluate and compare
Output: Recommended choice
```

**4. 問題解決：**

```
Input: Complex scenario
Task: Break down and solve
Output: Solution
```

## 比較：エージェントの種類別

```
                  Reasoning  Tools  Memory  Multi-turn
                  ─────────  ─────  ──────  ──────────
intro.ts              ✗        ✗      ✗        ✗
translation.ts        ~        ✗      ✗        ✗
think.ts (here)       ✓        ✗      ✗        ✗
simple-agent.ts       ✓        ✓      ✗        ~
memory-agent.ts       ✓        ✓      ✓        ✓
react-agent.ts        ✓✓       ✓      ~        ✓
```

凡例：
- ✗ = なし
- ~ = 限定的／暗黙的
- ✓ = あり
- ✓✓ = 高度／明示的

## 要点

1. **システムプロンプトで推論が可能になる**：適切な設定により、LLMを推論エージェントへと変貌させられる
2. **限界もある**：純粋なLLMによる推論は、複雑な問題で誤りが生じやすい
3. **ツールが役立つ**：外部計算（電卓など）により精度が向上する
4. **反復が重要**：多段階の推論パターン（ReActなど）の方が効果的である
5. **透明性が有用**：推論プロセスを可視化することで、デバッグや検証が容易になる

## 次のステップ

基本的な推論を理解した後は：
- **ツールを追加する**：エージェントに電卓、データベース、APIを利用させる
- **検証を実装する**：回答を確認し、エラー時には再試行する
- **思考の連鎖を活用する**：推論を明示化する
- **ReActパターンを適用する**：推論とツール利用を体系的に組み合わせる

この例は、推論と外部機能を組み合わせた、より高度なエージェントアーキテクチャの基盤となる。
