# コード解説: `tree-of-thought.ts`

この解説は実際のコード構造に沿っているため、ToTの各概念を具体的な関数に対応付けることができる。

## 実行

```bash
npx tsx examples/12_tree-of-thought/tree-of-thought.ts
```

---

## 1) セットアップ: モデル、スキーマ、定数

ファイルの先頭：

- `HYPOTHESIS_TYPES` は、競合する4つの分岐を定義する。
- `BEHAVIOR_INPUT` はケースの説明である。
- `hypothesisSchema`、`scoreSchema`、`rankingSchema`、`analysisSchema` は、各フェーズのJSONコントラクトを定義する。
- `Hypothesis`、`ScoreResult`、`RankingResult`、`AnalysisResult` は、各スキーマが返す値のTypeScriptインターフェースであり、`ScoredHypothesis` は仮説とそのスコアをまとめたものである。
- `promptJson<T>(schema, userText)` は、以下を行う共通ユーティリティである：
  - チャット履歴をリセットし、
  - スキーマの文法を適用し、
  - JSONをパース・修正して `T` 型として返す（例：`promptJson<Hypothesis>(...)`）。

これにより、各フェーズの関数はパーサーの定型コードではなく、ロジックに特化したままとなる。

---

## 2) フェーズ 1（分岐）: `developHypothesis()`

`developHypothesis(behavior, hypothesisType)` が行う処理は一つだけである：

- モデルに厳密に一つの視点から推論するよう促し、
- 構造化オブジェクトを返す：
  - `name`
  - `argument`
  - `signals`
  - `counter_evidence`

`runTreeOfThoughtMotivationAnalysis()` では、これが `HYPOTHESIS_TYPES` をループで回し、4つの競合する分岐を生成する。

---

## 3) フェーズ 2（スコア）: `scoreHypothesis()` + `rerankHypotheses()`

### 分岐ごとの生スコア

`scoreHypothesis(behavior, hypothesis)` は以下を返す：

- `score`（数式による生の数値スコア）、
- `details`（`explanatory_power`、`plausibility`、`falsifiability`）、
- `blindSpot`、
- `reasoning`。

LLMは3つの基準のみを判定する。小規模モデルの演算精度は信頼性に欠けるため、加重合計（`0.45 * explanatory_power + 0.35 * plausibility + 0.20 * falsifiability`）はコード内で計算される。

プロンプト内のJSONサンプルでは、数値の代わりにプレースホルダー（`<your score 1-10>`）が使用されている。サンプルに具体的な数値を入れると、小規模モデルがそれをそのままコピーしてしまうため、すべての仮説が同じスコアになり、ランキングプロンプトのサンプルである `[2, 1, 4, 3]` が勝者を決定してしまう。文法によってすでにJSONの形式が強制されているため、サンプルではフィールドを示すだけでよい。

### 同点回避キャリブレーションパス

`rerankHypotheses(behavior, scoredHypotheses)` は、同点のない厳格な順位付けを強制し、その後順位をキャリブレーション済みスコアにマッピングする：

- rank1 -> `8.8`
- rank2 -> `8.1`
- rank3 -> `7.4`
- rank4 -> `6.7`

順位付けは、すべての仮説ID（`1..n`）がそれぞれちょうど1回ずつ指定されている場合にのみ適用される。そうでない場合は、生のスコアがそのまま保持される。キャリブレーション済みの仮説は新しいオブジェクトであり、`score` にはキャリブレーション後の値が、`rawScore` には数式によるスコアが格納されるため、両者を並べて表示できる。

このため、コンソールには以下のように表示される：

- 取得した生の評価値
- その後、プルーニングに使用されるキャリブレーション済みスコア

これにより、学習者はシステムが分岐選択に*実際に*何を用いているかを確認できる。

---

## 4) フェーズ 3 (プルーニング): `pruneHypotheses()`

`pruneHypotheses(scoredHypotheses)`:

- スコアの降順でソートし、
- 最上位のものを保持し、
- `discarded` ブランチを返す。

これが本例におけるToTの構造的な核心である。最上位のものが残り、代替案は除外される。

---

## 5) フェーズ 4 (結論): `createConclusion()`

`createConclusion(behavior, winner)` は、以下のみを用いて最終的な分析を構築する：

- 勝者名
- 勝者引数
- 勝者シグナル

除外されたブランチは最終的な回答に反映されない。
この意図的な制限は、コンソールブロック `WHAT TOT LOST IN THIS RUN` に示されている。

---

## 6) オーケストレーションフロー: `runTreeOfThoughtMotivationAnalysis()`

この関数はエンドツーエンドのコントローラーである：

1. 分岐（仮説収集）
2. スコアリング（生値 + キャリブレーション済み）
3. 枝刈り（勝者 + 除外）
4. 結論付け（勝者のみ）
5. 出力表示 + 可視化ヘルパー呼び出し

可視化は意図的に以下に委譲されている：

- `writeToTMotivationVisualization(...)`

これにより、サンプルファイルはToTの制御フローに特化したままとなる。

---

## 推奨されるコードの読解順

以下の順序で関数を読み進める：

1. `promptJson`
2. `developHypothesis`
3. `scoreHypothesis`
4. `rerankHypotheses`
5. `pruneHypotheses`
6. `createConclusion`
7. `runTreeOfThoughtMotivationAnalysis`

この順序は実行時のフローを反映しており、ファイルが格段に理解しやすくなる。
