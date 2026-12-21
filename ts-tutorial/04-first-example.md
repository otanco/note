# 04. 最初の例 `01_intro` を読む

ソースは [../examples/01_intro/intro.ts](../examples/01_intro/intro.ts) です。

## 全体の流れ

```text
型付きコード
    ↓
node-llama-cpp
    ↓
llama.cpp
    ↓
ローカルのGGUFモデル
```

この例は、モデルを読み込んで「`do you know node-llama-cpp`」と尋ねるだけの、シンプルなプログラムです。

## 1. ライブラリを読み込む

```ts
import { getLlama, LlamaChatSession } from "node-llama-cpp";
import { fileURLToPath } from "url";
import path from "path";
```

- `getLlama`: llama.cppの実行環境を作る
- `LlamaChatSession`: 会話を管理する
- `path`, `url`: ファイルパスを扱うNode.js標準の機能

## 2. 今のファイルの位置を求める

```ts
const __dirname = path.dirname(fileURLToPath(import.meta.url));
```

モデルファイルを「このファイルからの相対パス」で探すために使います。

## 3. 実行環境を作る

```ts
const llama = await getLlama();
```

`await` は、準備が完了するまで待つ意味です。

## 4. モデルを読み込む

```ts
const model = await llama.loadModel({
  modelPath: path.join(
    __dirname,
    "..",
    "..",
    "models",
    "Qwen3-1.7B-Q8_0.gguf"
  )
});
```

`models/Qwen3-1.7B-Q8_0.gguf` を読み込みます。ファイルがないとここでエラーになります。

## 5. 会話の作業領域を作る

```ts
const context = await model.createContext();
const session = new LlamaChatSession({
  contextSequence: context.getSequence(),
});
```

- `context`: モデルが作業に使う領域
- `session`: プロンプトと回答の会話履歴を管理する

## 6. 質問して回答を受け取る

```ts
const prompt = `do you know node-llama-cpp`;
const a1 = await session.prompt(prompt);
console.log("AI: " + a1);
```

`session.prompt()` が回答を生成するまで待ってから、`console.log` で表示します。

## 7. 後片付け

```ts
session.dispose();
context.dispose();
model.dispose();
llama.dispose();
```

メモリやGPUリソースを解放します。順番は **session → context → model → llama** です。

## C言語との対応を意識すると

| TypeScript | 考え方 |
|---|---|
| `await getLlama()` | 初期化処理を待ちながら実行 |
| `await llama.loadModel(...)` | モデルファイルを読み込む |
| `new LlamaChatSession(...)` | 会話状態を持つオブジェクトを作る |
| `dispose()` | 使い終わったリソースを解放する |

## 小さな練習

1. `prompt` の文字列を変えて実行する
2. モデルファイル名を変えて、どこでエラーになるか確認する
3. `dispose()` を呼ぶ意味を自分の言葉で説明する

まずは「モデルを読み込む → 会話を作る → 質問する → 後片付けする」の流れをつかめれば十分です。
