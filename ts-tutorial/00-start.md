# 00. このチュートリアルについて

## 何を学ぶプロジェクトか

このプロジェクトは、**AIエージェントをフレームワークなしで一つずつ作る**ための教材です。

AIエージェントの基本形は次のとおりです。

```text
AIエージェント = LLM + システムプロンプト + ツール + メモリ + 考え方のパターン
```

最初はローカルのAIモデルを1回呼び、最後にツールやメモリを持つエージェントまで進みます。

## 前提知識

- C言語の基本的な読み書きができること
- TypeScriptは初心者でよい（この資料で最低限を説明します）
- Node.js 20以上を推奨
- メモリは8GB以上、16GB以上あると安心

## 準備

プロジェクトのルートで次を実行します。

```bash
npm ci
npm run typecheck
```

- `npm ci`: `package-lock.json` に従って依存パッケージを入れる
- `npm run typecheck`: TypeScriptの型エラーを検査する

## 最初のモデルを取得する

`01_intro` には `models/Qwen3-1.7B-Q8_0.gguf` が必要です。

```bash
mkdir -p models
npx node-llama-cpp pull --dir ./models \
  hf:Qwen/Qwen3-1.7B-GGUF:Q8_0 \
  --filename Qwen3-1.7B-Q8_0.gguf
```

モデルは数GBあります。取得に時間がかかる場合があります。

## 最初の例を実行する

```bash
npx tsx examples/01_intro/intro.ts
```

TypeScriptをコンパイルしてから実行するのではなく、`tsx` が直接実行します。

## 外部APIを使う例について

`02_openai-intro` だけは外部APIを使います。APIキーが必要なため、最初は後回しで構いません。

```bash
cp .env.example .env
```

`.env` に `OPENAI_API_KEY` を設定します。`.env` はGitにコミットしないでください。

## おすすめの読み方

各例には3つの資料があります。

1. `CONCEPT.md`: 何のために存在するか
2. `CODE.md`: コードの説明
3. `.ts`: 実際のコード

まず `CONCEPT.md` を読み、次に `CODE.md` と `.ts` を照らし合わせ、最後に実行すると理解しやすくなります。
