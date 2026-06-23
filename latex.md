# LaTeXの表示テスト

GitHubで数式が正しく表示されるかテストします。

## 1. 文中に埋め込む数式（インライン表示）
文章の途中に数式を入れたい場合は、ドル記号1つ `$ ... $` で囲みます。

例えば、直角三角形の斜辺の長さを求めるピタゴラスの定理は $a^2 + b^2 = c^2$ です。
また、有名なアインシュタインの等価性を示す式は $E = mc^2$ となります。

## 2. 独立した行で表示する数式（ディスプレイスタイル）
数式を中央揃えで大きく目立たせたい場合は、ドル記号2つ `$$...$$` で囲みます。

### 二次方程式の解の公式
$$x = \frac{-b \pm \sqrt{b^2 - 4ac}}{2a}$$

### ガウスの法則（マクスウェル方程式の一つ）
$$\oint_S \mathbf{E} \cdot d\mathbf{A} = \frac{Q}{\varepsilon_0}$$

### 行列の表現
$$\begin{pmatrix}
a & b \\
c & d
\end{pmatrix}
\begin{pmatrix}
x \\
y
\end{pmatrix}
=
\begin{pmatrix}
ax + by \\
cx + dy
\end{pmatrix}$$