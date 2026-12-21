# コード解説：translation.ts

このファイルでは、**システムプロンプト**を用いてAIエージェントを特定のタスク（今回は専門的なドイツ語翻訳）に特化させる方法について解説する。

## コードのステップバイステップ解説

### 1. 必要なモジュールのインポート

```typescript
import {
  getLlama, LlamaChatSession, LlamaLogLevel, TemplateChatWrapper,
} from "node-llama-cpp";
import {fileURLToPath} from "url";
import path from "path";
```

- 導入例に加え、`LlamaLogLevel`（ログ出力を抑制）と`TemplateChatWrapper`（モデルのチャット形式、ステップ3参照）を使用する。

### 2. モデルの初期化と読み込み

```typescript
const __dirname = path.dirname(fileURLToPath(import.meta.url));

const llama = await getLlama();
const model = await llama.loadModel({
    modelPath: path.join(
        __dirname,
        "../",
        "models",
        "hf_giladgd_Apertus-8B-Instruct-2509.Q6_K.gguf"
    )
});
```

#### なぜApertus-8Bなのか？
Apertus-8Bは、1,000以上の言語をサポートするために特別に訓練された多言語言語モデルであり、学習データの40%を非英語言語が占めている。このため、翻訳タスクにおいて優れた選択肢となる：

1. **膨大な多言語対応**: スイス・ドイツ語やロマンシュ語といった代表性の低い言語を含む、ネイティブ対応1,811言語にわたる15兆トークンで学習されている。
2. **より大規模なモデル**: 80億パラメータを備え、intro.tsの例よりも大規模であるため、より優れた理解力と出力品質を実現している。
3. **翻訳特化型の学習**: 翻訳システムを含むアプリケーション向けに明示的に設計されている。
4. **Q6_K量子化**: 6ビット量子化により、品質とファイルサイズの良好なバランスを実現している。

**実験の提案**: このモデルを他のモデルに差し替えて、翻訳品質を比較してみよう！例えば：
- より小規模な3Bモデルを使用して、サイズが翻訳精度にどう影響するかを確認する
- 単言語モデルを使用して、多言語学習がなぜ重要なのかを示す
- 翻訳特化の学習を受けていない汎用モデルを使用する

Apertusの詳細はこちら [arXiv](https://arxiv.org/abs/2509.14233)

### 3. システムプロンプトでコンテキストとチャットセッションを作成する

```typescript
const context = await model.createContext();

const chatWrapper = new TemplateChatWrapper({
    template: "<|system_start|>{{systemPrompt}}<|system_end|><|developer_start|>Deliberation: disabled\nTool Capabilities: disabled<|developer_end|>{{history}}<|assistant_start|>{{completion}}<|assistant_end|>",
    historyTemplate: {
        system: "<|system_start|>{{message}}<|system_end|>",
        user: "<|user_start|>{{message}}<|user_end|>",
        model: "<|assistant_start|>{{message}}<|assistant_end|>"
    }
});

const session = new LlamaChatSession({
    contextSequence: context.getSequence(),
    chatWrapper,
    systemPrompt: `Du bist ein erfahrener wissenschaftlicher Übersetzer...`
});
```

**intro.tsとの主な違い**: **systemPrompt**だ！

#### なぜ明示的な `chatWrapper` が必要なのか？
各チャットモデルは、それぞれ独自の形式で会話が行われることを前提としている。Apertusでは、ターンの区切りに `<|user_start|>` のような特殊トークンを使用し、回答の末尾に `<|assistant_end|>` を付ける。node-llama-cppは通常、GGUFファイルに格納されたチャットテンプレートからその形式を読み取るが、このApertusファイルにはテンプレートが含まれていない。テンプレートがない場合、Llama 2の形式にフォールバックされる。その場合、モデルは翻訳ではなく言い換えを行い、終了トークンを出力せず、コンテキストが一杯になるまでテキストを繰り返し出力する。`TemplateChatWrapper` は形式を明示的に規定することで、モデルが一度だけ回答して停止するようにしている。

#### システムプロンプトとは？
システムプロンプトは、エージェントの役割、振る舞い、およびルールを定義するものだ。いわばAIに職務記述書を渡すようなものである：

```
┌─────────────────────────────────────┐
│       System Prompt                 │
│  "You are a professional translator"│
│  + Detailed instructions            │
│  + Rules to follow                  │
└─────────────────────────────────────┘
         ↓
    Affects every response
```

### 4. システムプロンプトの解説

システムプロンプト（ドイツ語）は、モデルに次のように指示する：

**役割：**

```
"Du bist ein erfahrener wissenschaftlicher Übersetzer für technische Texte 
aus dem Englischen ins Deutsche."
```

翻訳：「あなたは英語からドイツ語への技術文書の経験豊富な科学翻訳者である。」

**タスク：**

```
"Deine Aufgabe: Erstelle eine inhaltlich exakte Übersetzung..."
```

翻訳：「あなたのタスク：完全な意味と技術的な正確性を維持した、内容に忠実な翻訳を作成すること。」

**ルール（33～41行目）：**
1. すべての技術的な記述を正確に保持すること
2. 慣用的で流暢なドイツ語を使用すること
3. 直訳的な文構造を避けること
4. 正しい用語を使用すること（例：「Multi-Agenten-System」）
5. 数値にはドイツ語の表記法を用いること（例：「54 %」）
6. 複合語をドイツ語の文法に合わせて調整すること
7. 意味を保持しつつ、過度に複雑な文は短縮すること
8. 中立的で科学的な文体を用いること

**重要な指示（48行目）：**

```
"DO NOT add any addition text or explanation. ONLY respond with the translated text"
```

- モデルに翻訳のみを返すよう強制する
- 「Here's the translation:」という前置きは不要
- 解説やコメントは不要

### 5. 翻訳クエリ

```typescript
const q1 = `Translate this text into german: 

We address the long-horizon gap in large language model (LLM) agents by en-
abling them to sustain coherent strategies in adversarial, stochastic environments.
...
`;
```

- LLMエージェントに関する学術的な要旨（HexMachinaの論文）を含む
- 専門用語を含む複雑な技術的内容
- モデルの以下の能力を検証する：
  - AI/MLの技術的概念の理解
  - 正確な翻訳
  - 詳細なシステムプロンプトルールの遵守

### 6. 翻訳の実行

```typescript
const a1 = await session.prompt(q1);
console.log("AI: " + a1);
```

- モデルに翻訳リクエストを送信する
- モデルは以下を行う：
  1. システムプロンプト（自身の「役割」）を読み取る
  2. ユーザーのリクエストを読み取る
  3. システムプロンプトのすべてのルールを適用する
  4. ドイツ語訳を生成する

### 7. クリーンアップ

```typescript
session.dispose()
context.dispose()
model.dispose()
llama.dispose()
```

- intro.tsと同様のクリーンアップ
- 終了時は必ずリソースを解放する

## 解説する主要概念

### 1. 特化のためのシステムプロンプト
システムプロンプトは、汎用LLMを特化型エージェントへと変貌させる：

```
General LLM + System Prompt = Specialized Agent
                              (Translator, Coder, Analyst, etc.)
```

### 2. 詳細な指示が重要
以下のアプローチを比較する：

**❌ 最小限のアプローチ：**

```typescript
systemPrompt: "Translate to German"
```

**✅ この例（詳細版）：**

```typescript
systemPrompt: `
  You are a professional translator
  Follow these rules:
  - Rule 1
  - Rule 2
  - Rule 3
  ...
`
```

詳細なアプローチの方が、はるかに良好で一貫性のある結果が得られる。

### 3. 出力形式の制約
「DO NOT add any addition text」という行は、出力制御の一例である：

**制約なし：**

```
AI: Here's the translation of the text you provided:

[German text]

I hope this helps! Let me know if you need anything else.
```

**制約あり：**

```
AI: [German text only]
```

## 何をもってこれを「エージェント」とするのか？

これが**特化型エージェント**である理由は以下の通りである：

1. **特定の役割**：明確な目的（翻訳）を持つ
2. **制約された挙動**：特定のルールやガイドラインに従う
3. **一貫した出力**：予測可能でフォーマット済みの結果を生成する
4. **ドメイン専門知識**：科学的・技術的なコンテンツに最適化されている

## 期待される出力

実行すると、すべてのルールに従った英語の抄録のドイツ語訳が表示される：
- 適切なドイツ語の学術スタイル
- 正しい専門用語
- ドイツ語の数値表記（例：「54 %」）
- 余計な解説なし

品質はモデルの学習状況や規模に依存する。Apple M1 Maxでは、翻訳に約20秒かかる。8Bモデルは、常にすべてのルールに従うとは限らない。例えば、「54 %」ではなく「54%igen」と記述したり、翻訳の前に短いラベルを付したりすることがある。

## 実験アイデア

1. **異なるモデルを試す**:
  - Apertus-8Bをより小規模なモデル（3B）に差し替えて、サイズによる影響を確認する
  - 英語単言語モデルを試して、多言語学習の重要性を示す
  - 異なる量子化レベル（Q4, Q6, Q8）のモデルを使用して、品質とサイズを比較する

2. **システムプロンプトを変更する**:
  - 特定のルールを一つずつ削除して、その影響を確認する
  - 翻訳先の言語を変更する
  - スタイル（フォーマルかカジュアルか）を調整する

3. **異なるコンテンツでテストする**:
  - 技術ドキュメント
  - クリエイティブライティング
  - ビジネスコミュニケーション
  - 単純な文 vs. 複雑な文

各実験を通じて、システムプロンプト、モデル選定、そしてプロンプトエンジニアリングがどのように相互に作用して、効果的なAIエージェントを構築するのかを理解できるようになる。