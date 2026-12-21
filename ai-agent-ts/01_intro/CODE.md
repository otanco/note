# コード解説: intro.ts

このファイルでは、node-llama-cppを用いてローカルLLM（大規模言語モデル）と行う最も基本的なやり取りを紹介する。

## コードのステップバイステップ解説

### 1. 必要なモジュールのインポート

```typescript
import {
    getLlama,
    LlamaChatSession,
} from "node-llama-cpp";
import {fileURLToPath} from "url";
import path from "path";
```

- **getLlama**: llama.cppランタイムを初期化するメイン関数
- **LlamaChatSession**: モデルとのチャット会話を管理するクラス
- **fileURLToPath** および **path**: ファイルパスを扱うための標準的なNode.jsモジュール

### 2. ディレクトリパスの設定

```typescript
const __dirname = path.dirname(fileURLToPath(import.meta.url));
```

- ESモジュールにはデフォルトで `__dirname` がないため、手動で作成する。
- これにより、現在のファイルのディレクトリパスが得られる。
- このスクリプトを基準としてモデルファイルの位置を特定するために必要となる。

### 3. Llamaランタイムの初期化

```typescript
const llama = await getLlama();
```

- メインのllama.cppインスタンスを作成する。
- これにより、モデル推論用の基盤となるC++ランタイムが初期化される。
- モデルを読み込む前に行う必要がある。

### 4. モデルの読み込み

```typescript
const model = await llama.loadModel({
    modelPath: path.join(
        __dirname,
        "../",
        "models",
        "Qwen3-1.7B-Q8_0.gguf"
    )
});
```

- 量子化済みモデルファイル（GGUF形式）を読み込む。
- **Qwen3-1.7B-Q8_0.gguf**: 17億パラメータのモデルを8ビットに量子化したもの。
- モデルはリポジトリルートの `models` フォルダに格納されている。
- モデルをメモリに読み込むのに数秒かかる。

### 5. コンテキストの作成

```typescript
const context = await model.createContext();
```

- **コンテキスト**はモデルのワーキングメモリを表す。
- 会話履歴と現在の状態を保持する。
- サイズ制限がある（デフォルト：モデルの最大コンテキストサイズ）。
- すべてのプロンプトと応答はこのコンテキストに格納される。

### 6. チャットセッションの作成

```typescript
const session = new LlamaChatSession({
    contextSequence: context.getSequence(),
});
```

- **LlamaChatSession**: チャット形式のやり取りのための高レベルAPI
- コンテキスト内のシーケンスを使用して会話状態を維持する。
- プロンプトのフォーマットと応答のパースを自動的に処理する。

### 7. プロンプトの定義

```typescript
const prompt = `do you know node-llama-cpp`;
```

- 使用しているライブラリをモデルが認識しているかを確認するための簡単な質問。
- これは処理のためにモデルに送信される。

### 8. プロンプトの送信と応答の取得

```typescript
const a1 = await session.prompt(prompt);
console.log("AI: " + a1);
```

- **session.prompt()**: プロンプトをモデルに送信し、完了を待機する。
- モデルは学習内容に基づいて応答を生成する。
- 応答を「AI:」というプレフィックス付きでコンソールにログ出力する。

### 9. リソースのクリーンアップ

```typescript
session.dispose()
context.dispose()
model.dispose()
llama.dispose()
```

- **重要**: 使用後は必ずリソースを解放すること
- メモリとGPUリソースを解放する
- 長時間稼働するアプリケーションでのメモリリークを防ぐ
- 必ずこの順序（セッション → コンテキスト → モデル → llama）で実行すること

## 解説する主要概念

1. **LLMの基本初期化**: モデルの読み込みと推論コンテキストの作成
2. **シンプルなプロンプティング**: 質問の送信と応答の受信
3. **リソース管理**: 割り当てたリソースの適切なクリーンアップ

## 期待される出力

このスクリプトを実行すると、次のような出力が表示されるはずです：

```
AI: Yes, I'm familiar with node-llama-cpp. It's a Node.js binding for llama.cpp...
```

具体的な応答は、モデルの学習データや生成パラメータによって異なる。
