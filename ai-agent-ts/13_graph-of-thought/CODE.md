# コード解説：`graph-of-thought.ts`

これは、例13で使用されているGoT実装のコードファーストによる解説である。

## 実行

```bash
npx tsx examples/13_graph-of-thought/graph-of-thought.ts
```

---

## 1) コアグラフオブジェクト：`ThoughtGraph`

`ThoughtGraph`は中核となるデータ構造である。

### 保存済み状態

- `nodes: Map<string, ThoughtNode>`
- `edges: Map<string, string[]>` (ノードID -> 親ID)
- 連続するノードID用の `nextId` (`n1`, `n2`, ...)

### 主要メソッド

- `addNode(type, content, meta, parentIds)`
- `get(id)` (IDが存在しない場合は例外をスローする)
- `parents(id)`
- `byType(type)`
- `printGraph()` (全ノードとエッジのデバッグトレース)

各 `ThoughtNode` は、`id`、`type`（`"root" | "hypothesis" | "contrast" | "synthesis" | "refined" | "conclusion"`）、`content`、`score`、および追加データ用の `meta` オブジェクトを持つ。

これにより、この例はツリー型ではなく、真にグラフ型となる。

---

## 2) 共通のJSON呼び出しユーティリティ: `promptJson()`

`promptJson<T>(schema, userText)` は、すべての処理で再利用される：

- チャット履歴をリセットし、
- スキーマの文法を適用し、
- JSONを安全にパースして `T` 型として返す（スキーマごとに1つのインターフェース、例：`HypothesisResult`、`ContrastResult`）。

これにより、すべての操作関数が簡潔になり、グラフロジックに特化したものとなる。

---

## 3) フェーズ関数（および各関数が生成するノードタイプ）

### `branch(...)` -> `hypothesis` ノード

- 入力: ルートの挙動 + 仮説レンズ
- 出力: レンズごとに1つのノード
- 親: 常にルート

### `scoreAll(...)` -> hypothesis ノードの `score` を更新する

- 仮説ごとの生の基準スコアリング。LLMが3つの基準を判定し、重み付きスコア（`0.45 / 0.35 / 0.20`）をコード内で算出する。
- プロンプトのJSONサンプルにはプレースホルダー（`<your score 1-10>`）を使用する。小規模なモデルは具体的なサンプル数値をすべての回答にコピーしてしまうためである。
- キャリブレーション済みのスプレッドを用いた厳格なリランキングパス（同順位なし）。ランキングは、すべての仮説IDが正確に1回ずつ指定されている場合のみカウントされる。
- スコアをグラフノードに書き戻す。

### `contrast(...)` -> `contrast` ノード

- 入力: 2つの仮説ノード
- 出力: 矛盾ノード
- 親: 比較対象の両ノード

### `refine(...)` -> `refined` ノード

- 入力: 弱いノード + 強いノード/コンテキスト
- 出力: 弱い論拠の改善版
- 親: 両方のソースノード

### `aggregate(...)` -> `synthesis` ノード

- 入力: 複数のソースノード
- 出力: 統合された合成結果
- 親: すべてのソースノード

### `conclude(...)` -> `conclusion` ノード

- 入力: 選定された価値の高いストランド
- 出力: 最終的な統合分析
- 親: 複数の合成/対比/精緻化ノード

---

## 4) コントローラーフロー: `runGoTMotivationAnalysis()`

この関数がすべてを統括する：

1. `root` を作成
2. 4つの仮説に分岐
3. 仮説をスコアリングして再ランク付け
4. 対比ノードを構築
5. 弱/中程度のノードを精緻化
6. 2つの合成ノードを作成
7. 複数のストランドから結論を導き出す
8. グラフ + 最終的なナラティブを出力 + 可視化を生成

ランキングステップによって、どのノードが `strongA`、`strongB`、`medium`、`weak` と判定されるかが決まり、それが対比/精緻化の選択に影響を与える。

---

## 5) なぜこれが（単なる概念ではなく）コードでGoTなのか

`addNode(...)` 呼び出し内の親配列を確認してください：

- `contrast`: 親2つ
- `refine`: 親2つ
- `aggregate`: 親多数
- `conclusion`: 親多数

厳密な木構造探索において複数親を持つノードはあり得ない。それこそがGoTの具体的なコード上のシグネチャである。

---

## 6) 可視化の統合

可視化ロジックは意図的にヘルパーコードに切り出されている：

- `writeGoTMotivationVisualization(...)`

したがって、このサンプルファイルではグラフ操作とオーケストレーションに焦点を当てている。

---

## 推奨されるコードの読解順

1. `ThoughtGraph`クラス
2. `promptJson`
3. `branch`
4. `scoreAll`
5. `contrast`
6. `refine`
7. `aggregate`
8. `conclude`
9. `runGoTMotivationAnalysis`

これにより、実行時と同じ順序となり、最も分かりやすい学習パスが確保される。
