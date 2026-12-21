# コード解説: simple-agent-with-memory.ts

この例では、シンプルなエージェントに**永続的な記憶**機能を追加し、セッションをまたいで情報を記憶しつつ、重複した保存を巧みに回避できるようにしている。

## 主要構成要素

### 1. MemoryManagerのインポート

```typescript
import {MemoryManager} from "./memory-manager.ts";
```

エージェントの記憶をJSONファイルに永続化するためのカスタムクラス。記憶ストレージを一元化する。

### 2. メモリマネージャーの初期化

```typescript
const memoryManager = new MemoryManager('./agent-memory.json');
const memorySummary = await memoryManager.getMemorySummary();
```

- ファイルから既存の記憶を読み込む
- システムプロンプト用のフォーマット済みサマリーを生成する
- 旧記憶スキーマからの移行処理を行う

### 3. 推論機能を備えたメモリ認識型システムプロンプト

```typescript
const systemPrompt = `
You are a helpful assistant with long-term memory.

Before calling any function, always follow this reasoning process:

1. **Compare** new user statements against existing memories below.
2. **If the same key and value already exist**, do NOT call saveMemory again.
   - Instead, simply acknowledge the known information.
   - Example: if the user says "My name is Malua" and memory already says "user_name: Malua", reply "Yes, I remember your name is Malua."
3. **If the user provides an updated value** (e.g., "I actually prefer sushi now"), 
   then call saveMemory once to update the value.
4. **Only call saveMemory for genuinely new information.**

When saving new data, call saveMemory with structured fields:
- type: "fact" or "preference"
- key: short descriptive identifier (e.g., "user_name", "favorite_food")
- value: the specific information (e.g., "Malua", "chinua")

Examples:
saveMemory({ type: "fact", key: "user_name", value: "Malua" })
saveMemory({ type: "preference", key: "favorite_food", value: "chinua" })

${memorySummary}
`;
```

**機能内容:**
- 既存の記憶をプロンプトに含める
- 重複保存を防ぐための明示的な推論ガイドラインを提示する
- 保存前に比較するようエージェントに学習させる
- 更新すべき場合と既存データを認めるべき場合を指示する

### 4. saveMemory関数

```typescript
const saveMemory = defineChatSessionFunction({
    description: "Save important information to long-term memory (user preferences, facts, personal details)",
    params: {
        type: "object",
        properties: {
            type: {
                enum: ["fact", "preference"]
            },
            key: { type: "string" },
            value: { type: "string" }
        },
        required: ["type", "key", "value"]
    },
    async handler({ type, key, value }): Promise<string> {
        await memoryManager.addMemory({ type, key, value });
        return `Memory saved: ${key} = ${value}`;
    }
});
```

**機能内容:**
- すべての記憶に構造化キーバリュー形式を採用
- `type`は`enum`のみで宣言する：node-llama-cppはハンドラの`type`を`"fact" | "preference"`として型付けする（`type`と`enum`の両方を指定したスキーマでは、型が`undefined`のままになる）
- ファクトとプリファレンスの両方を同一のメソッドで保存
- 重複を自動的に処理（値が変更された場合は更新）
- JSONファイルに永続化
- 確認メッセージを返却

**パラメータ構成:**
- `type`: "fact" または "preference"
- `key`: 短い識別子（例: "user_name", "favorite_food"）
- `value`: 実際の情報（例: "Alex", "pizza"）

### 5. 会話例

```typescript
const prompt1 = "Hi! My name is Alex and I love pizza.";
const response1 = await session.prompt(prompt1, {functions});
// Agent calls saveMemory twice:
// - saveMemory({ type: "fact", key: "user_name", value: "Alex" })
// - saveMemory({ type: "preference", key: "favorite_food", value: "pizza" })

const prompt2 = "What's my favorite food?";
const response2 = await session.prompt(prompt2, {functions});
// Agent recalls from memory: "Pizza"
```

## 記憶の仕組み

### フロー図

```
Session 1:
User: "My name is Alex and I love pizza"
  ↓
Agent calls: saveMemory({ type: "fact", key: "user_name", value: "Alex" })
Agent calls: saveMemory({ type: "preference", key: "favorite_food", value: "pizza" })
  ↓
Saved to: agent-memory.json

Session 2 (after restart):
1. Load memories from agent-memory.json
2. Add to system prompt
3. Agent sees: "user_name: Alex" and "favorite_food: pizza"
4. Can use this information in responses

Session 3:
User: "My name is Alex"
  ↓
Agent compares: user_name already = "Alex"
  ↓
No function call! Just acknowledges: "Yes, I remember your name is Alex."
```

## MemoryManagerクラス

`memory-manager.ts`に配置：

```typescript
class MemoryManager {
  async loadMemories(): Promise<MemoryStore>        // Load from JSON (handles schema migration)
  async saveMemories(memories: MemoryStore)         // Write to JSON
  async addMemory(memory: NewMemory)                // Unified method for all memory types
  async getMemorySummary(): Promise<string>         // Format memories for system prompt
  extractKey(content: unknown): string              // Helper for migration
  extractValue(content: unknown): string            // Helper for migration
}
```

**メリット:**
- すべての記憶タイプに対応した単一の統一手法
- 重複の自動検出と防止
- 情報の変更に伴う値の自動更新

## 主要概念

### 1. 構造化記憶フォーマット
すべての記憶は、`memory-manager.ts`の`MemoryRecord`インターフェースという統一された構造を採用するようになった：

```typescript
interface MemoryRecord {
  type: string;       // "fact" or "preference"
  key: string;        // Identifier, e.g. "user_name"
  value: string;      // The actual data, e.g. "Alex"
  source: string;     // Where it came from, e.g. "user"
  timestamp: string;  // When it was saved/updated, e.g. "2025-10-29..."
}
```

### 2. インテリジェントな重複防止
エージェントは以下を行うよう学習されている：
- 保存前に**比較**する
- データが同一の場合は**スキップ**する
- 値が変更された場合は**更新**する
- 再保存せず、既存の記憶を**認識**する

### 3. 永続的な状態
- 記憶はスクリプトの再起動後も保持される
- メタデータと共にJSONファイルに保存される
- 起動時に読み込まれ、プロンプトに注入される

### 4. システムプロンプトへの記憶の統合
記憶は自動的にフォーマットされ、注入される：

```
=== LONG-TERM MEMORY ===

Known Facts:
- user_name: Alex
- location: Paris

User Preferences:
- favorite_food: pizza
- preferred_language: French
```

## これが重要な理由

**記憶がない場合：** エージェントは毎回ゼロから開始し、同じ質問を繰り返し行う。

**基本的な記憶機能がある場合：** エージェントは記憶するが、重複して保存してしまうことがある。

**高度な記憶機能がある場合：** エージェントは記憶し、さらに事前に推論を行うことで重複保存を回避する。

これにより以下が可能になる：
- ユーザー履歴に基づく**パーソナライズされた応答**
- **効率的なメモリ利用**（重複エントリなし）
- 連続性を感じさせる**自然な会話**
- コンテキストを維持する**状態保持型エージェント**
- 情報変更時の**自動更新**

## 期待される出力

**初回実行：**

```
User: "Hi! My name is Alex and I love pizza."
AI: "Nice to meet you, Alex! I've noted that you love pizza."
[Calls saveMemory twice - new information saved]
```

**2回目の実行（再起動後）：**

```
User: "What's my favorite food?"
AI: "Your favorite food is pizza! You mentioned that you love it."
[No function calls - recalls from loaded memory]
```

**3回目の実行（重複した発言）：**

```
User: "My name is Alex."
AI: "Yes, I remember your name is Alex!"
[No function call - recognizes duplicate, just acknowledges]
```

**4回目の実行（更新後の情報）：**

```
User: "I actually prefer sushi now."
AI: "Got it! I've updated your favorite food to sushi."
[Calls saveMemory once - updates existing value]
```

## 推論プロセス

システムプロンプトは、エージェントをこの意思決定ツリーに沿って明示的に誘導する：

```
New user statement
    ↓
Compare to existing memories
    ↓
    ├─→ Exact match? → Acknowledge only (no save)
    ├─→ Updated value? → Save to update
    └─→ New information? → Save as new
```

この推論優先のアプローチにより、エージェントは記憶操作においてより知的かつ効率的になる！