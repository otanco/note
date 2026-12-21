# 概念：永続的な記憶と状態管理

## 概要

永続的な記憶を追加することで、エージェントは状態を持たない応答機から、セッションをまたいでコンテキストや関係性を維持できるシステムへと進化する。

## 記憶の問題

```
Without Memory              With Memory
──────────────             ─────────────
Session 1:                  Session 1:
"I'm Alex"                 "I'm Alex" → Saved
"I love pizza"             "I love pizza" → Saved

Session 2:                  Session 2:
"What's my name?"          "What's my name?"
"I don't know"             "Alex!" ✓
```

## アーキテクチャ

```
┌─────────────────────────────────┐
│         Agent Session           │
├─────────────────────────────────┤
│  System Prompt                  │
│  + Loaded Memories              │
│  + saveMemory Tool              │
└────────┬────────────────────────┘
         │
         ↓
┌─────────────────────────────────┐
│      Memory Manager             │
├─────────────────────────────────┤
│  • Load from storage            │
│  • Save to storage              │
│  • Format for prompt            │
└────────┬────────────────────────┘
         │
         ↓
┌─────────────────────────────────┐
│   Persistent Storage            │
│   (agent-memory.json)           │
└─────────────────────────────────┘
```

## 仕組み

### 1. 起動

```
1. Load agent-memory.json
2. Extract facts and preferences
3. Add to system prompt
4. Agent "remembers" past information
```

### 2. 会話中

```
User shares information
       ↓
Agent recognizes important fact
       ↓
Agent calls saveMemory()
       ↓
Saved to JSON file
       ↓
Available in future sessions
```

### 3. 記憶の種類

**事実**: 一般情報

```json
{
  "memories": [
    {
      "type": "fact",
      "key": "user_name",
      "value": "Alex",
      "source": "user",
      "timestamp": "2025-10-29T11:22:57.372Z"
    }
  ]
}
```

**設定**:

```json
{
  "memories": [
    {
      "type": "preference",
      "key": "favorite_food",
      "value": "pizza",
      "source": "user",
      "timestamp": "2025-10-29T11:22:58.022Z"
    }
  ]
}
```

## 記憶の統合パターン

### システムプロンプトの強化

```
Base Prompt:
"You are a helpful assistant."

Enhanced with Memory:
"You are a helpful assistant with long-term memory.

=== LONG-TERM MEMORY ===
Known Facts:
- User's name is Alex
- User loves pizza"
```

### ツールを活用した保存

```
Agent decides when to save:
User: "My favorite color is blue"
      ↓
Agent: "I should remember this"
      ↓
Calls: saveMemory(type="preference", key="color", content="blue")
```

## 実世界での応用

**パーソナルアシスタント**
- 予定、好み、連絡先の管理
- 履歴に基づいたパーソナライズされた応答

**カスタマーサービス**
- 過去のやり取りと問題
- 顧客の好みとコンテキスト

**学習チューター**
- 生徒の進捗と苦手分野
- 履歴に基づいた適応型指導

**ヘルスケアアシスタント**
- 既往歴
- 服薬リマインダー
- 健康管理

## 記憶戦略

### 1. エピソード記憶
特定の出来事や会話を保存する：

```
- "On 2025-01-15, user asked about Python"
- "User struggled with async concepts"
```

### 2. 意味記憶
事実や知識を保存する：

```
- "User is a software engineer"
- "User prefers TypeScript over JavaScript"
```

### 3. 手続き記憶
やり方に関する情報を保存する：

```
- "User's workflow: design → code → test"
- "User's preferred tools: VS Code, Git"
```

## 課題と解決策

### 課題1：記憶の肥大化
**問題**：記憶が多すぎるとエージェントの動作が遅くなる
**解決策**：
- 重要度スコアリング
- 定期的なクリーンアップ
- 要約の圧縮

### 課題2：情報の矛盾
**問題**：「ユーザーはピザが好き」 vs 「ユーザーはヴィーガン」
**解決策**：
- 新しさに基づくタイムスタンプ
- 明示的な更新
- 矛盾解消ロジック

### 課題3：プライバシー
**問題**：記憶内の機密情報
**解決策**：
- 保存時の暗号化
- アクセス制御
- 有効期限ポリシー

## 主要概念

### 1. 永続性
記憶は保持される：
- アプリケーションの再起動
- システムの再起動
- 時間間隔

### 2. コンテキストの拡張
記憶がシステムプロンプトを強化する：

```
Prompt = Base + Memories + User Input
```

### 3. エージェント駆動型ストレージ
エージェントが何を記憶するかを決定する：

```
Important? → Save
Trivial? → Ignore
```

## 進化の道筋

```
1. Stateless → Each interaction independent
2. Session memory → Remember during conversation
3. Persistent memory → Remember across sessions
4. Distributed memory → Share across instances
5. Semantic search → Find relevant memories
```

## ベストプラクティス

1. **記憶の構造化**: 型（事実、好み、イベント）を活用する
2. **タイムスタンプの付与**: 情報が保存された時刻を把握する
3. **更新の有効化**: 古い情報の上書きを可能にする
4. **検索の実装**: 関連する記憶を効率的に見つける
5. **サイズの監視**: 無制限な増大を防ぐ

## 比較

```
Feature              Simple Agent    Memory Agent
───────────────────  ─────────────   ──────────────
Remembers names      ✗               ✓
Recalls preferences  ✗               ✓
Personalization      ✗               ✓
Context continuity   ✗               ✓
Cross-session state  ✗               ✓
```

## 要点

記憶機能により、エージェントは単なるツールからアシスタントへと進化する。関係性を構築し、パーソナライズされた体験を提供し、時間経過にかかわらずコンテキストを保持できる。

これは本番環境のAIエージェントシステムにおいて不可欠である。
