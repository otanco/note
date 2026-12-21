# コンセプト：AIエージェント向け「思考の原子（Atom of Thought: AoT）」パターン

## 核心となるアイデア

**思考の原子＝「推論のためのSQL」**

SQLが複雑なデータ操作を原子的で組み合わせ可能なステートメントに分解するように、AoTは推論を最小限の実行可能なステップに分解する。

## アトムとは何か？

アトムとは、以下の条件を満たす**推論の最小単位**のことである：
1. **たった一つ**のアイデアを表現する
2. **独立して検証可能**である
3. **決定論的に実行可能**である
4. 誤りを**隠蔽できない**

### 例

❌ **アトムではない**（複合ステートメント）：

```
"Search for rooms in Graz and filter by capacity"
```

✅ **アトム**（個別のステップ）：

```
1. Search for rooms in Graz
2. Filter rooms by minimum capacity of 30
```

## 3つのレイヤー

```
┌─────────────────────────────────┐
│   LLM (Planning Layer)          │
│   - Proposes atomic plan        │
│   - Does NOT execute            │
└─────────────────────────────────┘
              ↓
┌─────────────────────────────────┐
│   Validator (Safety Layer)      │
│   - Checks plan structure       │
│   - Validates dependencies      │
└─────────────────────────────────┘
              ↓
┌─────────────────────────────────┐
│   Executor (Execution Layer)    │
│   - Runs atoms deterministically│
│   - Manages state               │
└─────────────────────────────────┘
```

## 分離が重要な理由

### 従来のLLMアプローチ（ReAct）

```
LLM thinks → LLM acts → LLM thinks → LLM acts
```

**問題：** 実行ロジックがモデル内部（ブラックボックス）にある。

### 思考のアトム・アプローチ

```
LLM plans → System validates → System executes
```

**メリット：** 実行ロジックがコード内（ホワイトボックス）にある。

## メンタルモデル

AoTを、次のような違いと考えてほしい。

| 料理 | プログラミング |
|---------|------------|
| **レシピ**（AoT計画） | **アルゴリズム** |
| 「お湯を沸かす」 | `boilWater()` |
| 「パスタを入れる」 | `addPasta()` |
| 「8分間茹でる」 | `cook(8)` |

vs.

| 即興 | 自然言語 |
|-------------|------------------|
| 「夕食を作って」 | 「なんとかして」 |
| （なんとかする） | （ハルシネーションする） |

## 原子構造

```javascript
{
  "id": 2,
  "kind": "tool",           // tool | decision | final
  "name": "multiply",       // operation name
  "input": {                // explicit inputs
    "a": "<result_of_1>",   // reference to previous result
    "b": 3
  },
  "dependsOn": [1]          // must wait for atom 1
}
```

**なぜこの構造なのか？**
- `id`: 順序を確定させる
- `kind`: 操作種別を分類する
- `name`: 実行可能な関数を参照する
- `input`: データの流れを明示する
- `dependsOn`: 依存関係を宣言する

## 依存関係グラフ

アトムは**有向非巡回グラフ（DAG）**を形成する：

```
     ┌─────┐
     │  1  │ add(15, 7)
     └──┬──┘
        │
     ┌──▼──┐
     │  2  │ multiply(result_1, 3)
     └──┬──┘
        │
     ┌──▼──┐
     │  3  │ subtract(result_2, 10)
     └──┬──┘
        │
     ┌──▼──┐
     │  4  │ final
     └─────┘
```

**特性：**
- トポロジカル順序で実行可能
- 独立した分岐を並列化可能
- 失敗時は失敗したノードで停止
- 可視化とデバッグが容易

## 状態管理

```typescript
const state: Record<number, number> = {};

// After atom 1
state[1] = 22;  // result of add(15, 7)

// After atom 2
state[2] = 66;  // result of multiply(22, 3)

// After atom 3
state[3] = 56;  // result of subtract(66, 10)
```

**状態とは：**
- 明示的（キー・バリューマップ）
- アトム単位で不変（上書き不可）
- 追跡可能（全履歴）
- 検査可能（デバッグ）

## 比較：AoT vs ReAct

### 質問：「(15 + 7) × 3 - 10 はいくつですか？」

#### ReAct出力（テキスト）：

```
Thought: I need to add 15 and 7 first
Action: add(15, 7)
Observation: 22
Thought: Now multiply by 3
Action: multiply(22, 3)
Observation: 66
Thought: Finally subtract 10
Action: subtract(66, 10)
Observation: 56
Answer: 56
```

#### AoT出力（JSON）：

```json
{
  "atoms": [
    {"id": 1, "kind": "tool", "name": "add", "input": {"a": 15, "b": 7}},
    {"id": 2, "kind": "tool", "name": "multiply", "input": {"a": "<result_of_1>", "b": 3}, "dependsOn": [1]},
    {"id": 3, "kind": "tool", "name": "subtract", "input": {"a": "<result_of_2>", "b": 10}, "dependsOn": [2]},
    {"id": 4, "kind": "final", "name": "report", "dependsOn": [3]}
  ]
}
```

### 主な違い

| 項目 | ReAct | AoT |
|--------|-------|-----|
| **形式** | 自然言語 | 構造化データ |
| **検証** | 不可 | 実行前 |
| **テスト** | LLM全体をモック | 実行部を独立してテスト |
| **デバッグ** | テキストを読み込む | アトムNを検査 |
| **リプレイ** | 会話全体を再実行 | 任意のアトムから再実行 |
| **監査証跡** | 会話履歴 | データ構造 |

## AoTが真価を発揮する場面

### ✅ 最適な用途：
- **複数ステップのワークフロー**（予約、パイプライン）
- **APIオーケストレーション**（Aを呼び出し、Aの結果を用いてBを呼び出す）
- **金融取引**（監査可能、取り消し可能）
- **コンプライアンス重視のシステム**（全ステップをログに記録）
- **本番環境向けエージェント**（失敗時の処理がクリーンであること）

### ❌ 不向きな用途：
- **クリエイティブライティング**
- **自由度の高い探索**
- **ブレインストーミング**
- **単一ステップのクエリ**

## 現実世界での例え

**ReActは即興で料理するシェフのようなもの：**
- 柔軟
- クリエイティブ
- 完全に再現するのは困難
- ミスがプロセスの中に潜む

**AoTはレシピに従うようなもの：**
- 再現可能
- テスト可能
- ステップXで失敗した？ ステップX-1からやり直す
- すべての材料と操作が明示的

## 隠れたメリット：デバッグ可能性

問題が発生したとき：

**ReAct:**

```
"The model said something weird in iteration 7"
→ Re-read entire conversation
→ Guess where it went wrong
→ Hope it doesn't happen again
```

**AoT:**

```
"Atom 3 failed with 'Division by zero'"
→ Look at atom 3's inputs
→ Check where those inputs came from (atom 1, 2)
→ Fix tool or add validation
→ Re-run from atom 3
```

## 実装チェックリスト

✅ **LLM側：**
- [ ] システムプロンプトでJSON出力を強制
- [ ] 文法で有効なスキーマに制約
- [ ] アトムは最小限（各操作1つ）
- [ ] 依存関係を明示

✅ **システム側：**
- [ ] バリデータがツール名を検証
- [ ] バリデータが依存関係を検証
- [ ] エグゼキュータが参照を解決
- [ ] エグゼキュータは決定論的
- [ ] 状態は不変

## まとめ

**ReActは問いかける：**
「知能を持つエージェントなら、次に何と言うだろうか？」

**AoTは問いかける：**
「最小限で実行可能な計画は何か？」

本番環境のシステムでは、2番目の問いが求められる。
