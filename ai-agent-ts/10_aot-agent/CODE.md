# コード解説: aot-agent.ts

この例では、数学計算機をドメインとして、**Atom of Thought**プロンプティングパターンを実演する。

## 3フェーズアーキテクチャ

### フェーズ1：計画（LLM）

```typescript
async function generatePlan(userPrompt: string): Promise<Plan> {
    const grammar = await llama.createGrammarForJsonSchema(planSchema);
    const planText = await session.prompt(userPrompt, { grammar });
    return grammar.parse(planText);
}
```

**要点：**
- LLMは**構造化JSON**を出力する（文法により強制される）
- LLMは計算を実行しない
- 各アトムは1つの操作を表す
- 依存関係は明示的である（`dependsOn`配列）

**出力例：**

```json
{
  "atoms": [
    {"id": 1, "kind": "tool", "name": "add", "input": {"a": 15, "b": 7}},
    {"id": 2, "kind": "tool", "name": "multiply", "input": {"a": "<result_of_1>", "b": 3}},
    {"id": 3, "kind": "tool", "name": "subtract", "input": {"a": "<result_of_2>", "b": 10}},
    {"id": 4, "kind": "final", "name": "report", "dependsOn": [3]}
  ]
}
```

### フェーズ2：検証（システム）

```typescript
function validatePlan(plan: Plan): boolean {
    const allowedTools = new Set(Object.keys(tools));
    
    for (const atom of plan.atoms) {
        if (ids.has(atom.id)) throw new Error(`Duplicate ID`);
        if (atom.kind === "tool" && !allowedTools.has(atom.name)) {
            throw new Error(`Unknown tool: ${atom.name}`);
        }
        for (const depId of atom.dependsOn ?? []) {
            if (depId >= atom.id) throw new Error(`Atom ${atom.id} depends on a later atom`);
        }
    }
    return true;
}
```

**検証内容：**
- アトムIDの重複がないこと
- 許可されたツールのみが参照されていること
- 依存関係が、より小さいIDを持つ既存のアトムを指していること（アトムはID順に実行されるため、前方参照が満たされることはない）
- JSON構造が正しいこと

### フェーズ3：実行（システム）

```typescript
function executePlan(plan: Plan): ExecutionState {
    const state: ExecutionState = {};
    
    for (const atom of sortedAtoms) {
        // Resolve dependencies
        let resolvedInput: Record<string, unknown> = {};
        for (const [key, value] of Object.entries(atom.input ?? {})) {
            if (typeof value === 'string' && value.startsWith('<result_of_')) {
                const refId = parseInt(value.match(/\d+/)![0]);
                resolvedInput[key] = state[refId];
            }
        }
        
        // Execute
        state[atom.id] = tools[atom.name](resolvedInput.a as number, resolvedInput.b as number);
    }
    return state;
}
```

**主な動作：**
- アトムを順序通り（ID順）に実行する
- 状態から `<result_of_N>` の参照を解決する
- 各アトムは結果を `state[atom.id]` に格納する
- 実行は**決定論的**である（同一の計画 + 同一の状態 = 同一の結果）

## これが重要な理由

### ReActとの比較

| 項目 | ReAct | Atom of Thought |
|--------|-------|-----------------|
| **計画** | 暗黙的（LLMの推論内） | 明示的（JSON構造） |
| **実行** | LLMが次のステップを決定 | システムが計画に従う |
| **検証** | なし | 実行前 |
| **デバッグ** | 困難（テキストを辿る） | 容易（アトムを検査） |
| **テスト** | 困難（LLMをモック化） | 容易（実行部をテスト） |
| **失敗** | ハルシネーションが発生する可能性あり | 特定のアトムで失敗する |

### メリット

1. **隠れた推論なし**: すべての操作が明示的なアトムである
2. **テスト可能**: LLMを介さずに計画を実行できる
3. **デバッグ可能**: どのアトムが失敗したかを正確に把握できる
4. **監査可能**: 計画はテキストではなくデータ構造である
5. **決定論的**: 同一の入力 = 同一の出力（同一の計画が与えられた場合）

## ツールの実装

ツールは副作用のない**純粋関数**である：

```typescript
type ToolFn = (a: number, b: number) => number;

const tools: Record<string, ToolFn> = {
    add: (a, b) => {
        const result = a + b;
        console.log(`EXECUTING: add(${a}, ${b}) = ${result}`);
        return result;
    },
    // ... more tools
};
```

**なぜ純粋関数なのか？**
- テストが容易
- 再現が容易
- 隠れた状態がない
- 合成可能

## 状態の流れ

```
User Question
      ↓
[LLM generates plan]
      ↓
{atoms: [...]} ← JSON plan
      ↓
[System validates]
      ↓
Plan valid
      ↓
[System executes atom 1] → state[1] = result
      ↓
[System executes atom 2] → state[2] = result (uses state[1])
      ↓
[System executes atom 3] → state[3] = result (uses state[2])
      ↓
Final Answer
```

## エラー処理

```typescript
// Atom validation fails → re-prompt LLM
validatePlan(plan); // throws if invalid

// Tool execution fails → stop at that atom
if (b === 0) throw new Error("Division by zero");

// Dependency missing → clear error message
if (!(depId in state)) {
    throw new Error(`Atom ${atom.id} depends on incomplete atom ${depId}`);
}
```

## AoTを使うべき場面

✅ **AoTを使うべき場面：**
- 実行の監査可能性が求められる場合
- 障害からの復旧が必要な場合
- 依存関係のある複数のステップがある場合
- テストが重要な場合
- コンプライアンスが重要な場合

❌ **AoTを使うべきではない場面：**
- 単一ステップのタスク
- 創造的・探索的なタスク
- ブレインストーミング
- 自然な会話

## 拡張アイデア

1. ロールバック用の**補償アトムを追加**
2. アトムごとの**リトライロジックを追加**
3. **独立したアトムを並列化**（共有依存関係のないアトム）
4. デバッグ用の**計画を永続化**
5. **アトムグラフを可視化**（依存関係ツリー）