# コード解説: think.ts

このファイルでは、**論理的推論**や**定量的な問題解決**にシステムプロンプトを活用する方法を示し、LLMを特化型の推論エージェントとして構成する方法を解説する。

## ステップバイステップのコード解説

### 1. インポートとセットアップ（1〜8行目）

```typescript
import {
    getLlama,
    LlamaChatSession,
} from "node-llama-cpp";
import {fileURLToPath} from "url";
import path from "path";

const __dirname = path.dirname(fileURLToPath(import.meta.url));
```

- LLM連携用の標準的なインポート
- モデルファイルの場所を指定するためのパス設定

### 2. モデルの初期化と読み込み（10〜18行目）

```typescript
const llama = await getLlama();
const model = await llama.loadModel({
    modelPath: path.join(
        __dirname,
        "../",
        "models",
        "Qwen3-1.7B-Q6_K.gguf"
    )
});
```

- **Qwen3-1.7B-Q6_K**を使用：6ビット量子化を施した1.7Bパラメータモデル
- 翻訳例よりも小規模（1.7Bパラメータ vs 8Bパラメータ）
- Q6_K量子化により、サイズと品質のバランスを実現している

### 3. システムプロンプトの定義（19〜24行目）

```typescript
const systemPrompt = `You are an expert logical and quantitative reasoner.
    Your goal is to analyze real-world word problems involving families, quantities, averages, and relationships 
    between entities, and compute the exact numeric answer.
    
    Goal: Return the correct final number as a single value - no explanation, no reasoning steps, just the answer.
    `
```

**主要要素：**

1. **役割**: 「専門的な論理的・定量的推論者」
   - 数学的・分析的な思考に対する期待値を設定する。

2. **タスク範囲**: 「家族、数量、平均、関係性を含む実世界の文章題」
   - モデルにどのような種類の問題を想定しているかを伝える。
   - 複雑な計数や計算タスクへの準備を整える。

3. **出力制約**: 「正しい最終数値を単一の値として返すこと — 説明は不要」
   - 簡潔な出力を強制する。
   - 過程ではなく、答えのみを求める。

### なぜこのシステムプロンプト設計なのか？

このプロンプトは、特定の問題タイプ向けに設計されている：
- 複雑な家族関係を含む文章題
- 複数の入れ子状の条件
- 人物と数量の慎重な追跡が必要
- 算術計算が必要

### 4. コンテキストとセッションの作成（25～29行目）

```typescript
const context = await model.createContext();
const session = new LlamaChatSession({
    contextSequence: context.getSequence(),
    systemPrompt
});
```

- 会話用のコンテキストを作成する
- 推論システムプロンプトでセッションを初期化する
- チャットラッパーは不要（モデルのデフォルト形式を使用）

### 5. 複雑な文章題（31～40行目）

```typescript
const prompt = `My family reunion is this week, and I was assigned the mashed potatoes to bring. 
The attendees include my married mother and father, my twin brother and his family, my aunt and her family, my grandma 
and her brother, her brother's daughter, and his daughter's family. All the adults but me have been married, and no one 
is divorced or remarried, but my grandpa and my grandma's sister-in-law passed away last year. All living spouses are attending. 
My brother has two children that are still kids, my aunt has one six-year-old, and my grandma's brother's daughter has 
three kids under 12. I figure each adult will eat about 1.5 potatoes and each kid will eat about 1/2 a potato, except my 
second cousins don't eat carbs. The average potato is about half a pound, and potatoes are sold in 5-pound bags. 

How many whole bags of potatoes do I need? 
`;
```

**推論力を検証するため、意図的に複雑にしている：**

**カウント対象の人物：**
- 話し手 (1)
- 母と父 (2)
- 双子の兄弟 + 配偶者 (2)
- 兄弟の子供2人 (2)
- 叔母 + 配偶者 (2)
- 叔母の子供1人 (1)
- 祖母 (1) - 祖父は他界
- 祖母の兄弟 (1) - その妻（祖母の義姉妹）は他界
- 兄弟の娘 + 配偶者 (2)
- その子供たち3人 (3人だが、炭水化物は摂らない)

大人11人と子供6人で、そのうち3人がジャガイモを食べる：
11 × 1.5 + 3 × 0.5 = 18個 → 18 × 0.5 lb = 9 lb → **2袋**（1袋5 lb）。

**必要な計算：**
1. 大人の総数を数える
2. 子供の総数を数える
3. 食べない子供を引く
4. 必要なジャガイモ量を計算：(大人 × 1.5) + (食べる子供 × 0.5)
5. ポンドに換算：ジャガイモの総数 × 0.5 lb
6. 袋数に換算：ポンド ÷ 5（切り上げ）

**複雑な点：**
- 家族関係（誰が誰と結婚しているか）
- 故人（人数から差し引く）
- 特別な食事制限（再従兄弟は炭水化物を摂らない）
- 単位換算（ジャガイモ → ポンド → 袋）

### 6. 実行と表示（42～43行目）

```typescript
const answer = await session.prompt(prompt);
console.log(`AI: ${answer}`);
```

- 複雑な問題をモデルに送信する
- モデルは推論能力を駆使して問題を解く
- 最終的な数値のみを出力する（システムプロンプトに基づく）

### 7. 後処理（45～48行目）

```typescript
session.dispose()
context.dispose()
model.dispose()
llama.dispose()
```

- 標準的なリソースのクリーンアップ

## 解説する主要概念

### 1. 推論エージェントの設定
分析的思考を行うためのLLMの設定方法を以下に示す：

```
System Prompt → LLM becomes a "reasoning engine"
```

対話型AIの代わりに、以下が得られる：
- 焦点を絞った分析処理
- 数学的計算
- 論理的推論

### 2. 出力形式の制御
以下のアプローチを比較する：

**制約なし：**

```
AI: Let me work through this step by step.
First, I'll count the adults...
[lengthy explanation]
So the answer is 2 bags.
```

**制約あり（この例）：**

```
AI: 2
```

### 3. 問題の複雑性テスト
この例では、モデルの以下の能力を検証する：
- 複雑な自然言語の解析
- 複数のエンティティと関係性の追跡
- 算術演算の実行
- エッジケースへの対応（故人、食事制限）
- 単位換算の実行

### 4. 特化型タスクエージェント
タスク特化型エージェントの作成方法を以下に示す：

```
General LLM + "Reasoning Agent" System Prompt = Math Problem Solver
```

同様のパターンが以下にも適用できる：
- 論理パズル
- データ分析
- 科学的計算
- 統計的推論

## 課題と制約

### 1. モデルサイズの重要性
1.7Bパラメータのモデルでは、以下のような処理に苦戦する場合がある：
- 非常に複雑な計数問題
- ワーキングメモリを必要とする多段階の推論
- 問題におけるエッジケース

より大規模なモデル（7B、13B以上）は、一般的に推論タスクにおいてより高い性能を発揮する。

### 2. 隠れた推論
システムプロンプトでは「答えだけ」を求めているため、以下は確認できない：
- モデルの推論プロセス
- どこで誤りが生じた可能性があるか
- 信頼度

### 3. ツール利用不可
モデルは、以下を用いることなく、すべての計算を「頭の中」で行わなければならない：
- 電卓
- メモ作成
- 段階的な検証

後続の例（react-agentなど）では、モデルにツールを提供することでこの課題に対処している。

## AIエージェントにおいてこれが重要な理由

### 推論は不可欠
有用なエージェントにはすべて、推論能力が求められる：
- **計画エージェント**：一連の行動について推論する
- **リサーチエージェント**：情報を分析・統合する
- **意思決定エージェント**：選択肢とその結果を評価する

### システムプロンプトが挙動を左右する
この例は、同じモデルでも指示によって挙動が異なることを示している：
- 翻訳エージェント（前の例）
- 推論エージェント（この例）
- コードエージェント（後続の例）

### 複雑なエージェントの基盤
推論を促すプロンプトの出し方を理解することは、以下を追加する前に不可欠である：
- ツール（モデルに電卓を提供する）
- 記憶（過去の計算内容の保持）
- 多段階プロセス（ReActパターン）

## 期待される出力

このスクリプトを実行すると、次のような出力が得られるはずである：

```
AI: 2
```

正確な回答は、モデルの以下の能力に依存する：
- 家族全員を正しく数える
- 食事量を適用する
- 単位を換算する
- 袋単位で切り上げる

## このアプローチの改善

推論能力を向上させるには：
1. **より大規模なモデルを使用する**：7B以上のパラメータ
2. **段階的なプロンプトを追加する**：「計算過程を示す」
3. **ツールを提供する**：モデルに電卓を与える
4. **思考の連鎖（Chain-of-Thought）を活用する**：明示的な推論を促す
5. **回答を検証する**：複数回実行するか、複数のモデルを使用する

react-agentの例では、これらの改善点の一部が示されている。
