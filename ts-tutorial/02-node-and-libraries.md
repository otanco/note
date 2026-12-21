# 02. Node.jsと使用ライブラリ

## 実行環境

| ツール | 役割 |
|---|---|
| Node.js | TypeScriptで書いたプログラムを動かす実行環境 |
| npm | パッケージをインストールするツール |
| `tsx` | TypeScriptファイルを直接実行する |
| `tsc` | 型チェックを行う（このプロジェクトでは出力ファイルを作らない） |

Bunは使いません。インストールも不要です。

## 主なライブラリ

| ライブラリ | 役割 | 使う例 |
|---|---|---|
| `node-llama-cpp` | ローカルAIモデルを動かす | 01、03以降の多く |
| `dotenv` | `.env` から環境変数を読む | 02 |
| `openai` | 外部APIを呼ぶ | 02 |

Node.jsに標準で備わっている `path`、`url`、`fs`、`crypto` なども使います。これらは別途インストールしません。

## `node-llama-cpp` とは

`node-llama-cpp` は、TypeScriptから **llama.cpp** を使うためのライブラリです。

```text
TypeScript
    ↓
node-llama-cpp
    ↓
llama.cpp
    ↓
GGUFモデルファイル
```

GGUFは、AIモデルを保存するためのファイル形式です。`Q8_0` などは量子化の設定で、精度とサイズ・メモリ使用量のトレードオフを表します。

## ディレクトリの役割

| ディレクトリ | 役割 |
|---|---|
| `examples/` | 各学習例 |
| `helper/` | 共通の補助コード |
| `models/` | ダウンロードしたGGUFモデル |
| `logs/` | デバッグ出力 |

## よく使うコマンド

```bash
npm ci                         # 依存パッケージを入れる
npm run typecheck              # 型チェック
npx tsx examples/01_intro/intro.ts  # 例を実行
```

`package.json` にスクリプトや依存関係が書かれています。`package-lock.json` はインストールするバージョンを固定するためのファイルです。
