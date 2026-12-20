# AI Agents from Scratch — 日本語翻訳（非公式）

[pguso/agents-from-scratch](https://github.com/pguso/agents-from-scratch) の12レッスン
（`lessons/01` 〜 `lessons/12`）の**非公式**日本語翻訳です。原作者による公式翻訳ではありません。

## 構成

| パス | 内容 |
|------|------|
| `docs/01_basic_llm_chat.md` 〜 `docs/12_telemetry.md` | レッスン12本（Markdown） |
| `docs/agents-from-scratch-ja.html` | ブラウザで読める単一ファイル HTML 版（図を埋め込み済み・自己完結） |
| `diagrams/` | レッスンが参照する図画像（元リポジトリ由来・MIT） |
| `LICENSE` | 原著の MIT ライセンス全文 |

## 翻訳方法

- **翻訳モデル**: [PLaMo 3 Translate 8B](https://huggingface.co/pfnet/plamo-3-translate-8b)
  （Preferred Networks 製の翻訳特化 LLM）を、GGUF Q4_K_M 版を llama.cpp でローカル推論
- **パイプライン**: `translate.py`（Markdown 構造を考慮した翻訳）
  - コードブロックは翻訳せず原文のまま保持
  - 見出し・リストマーカーは一度剥がして翻訳し、その後再付与（構造の欠落を防止）
  - テーブルはセル単位で翻訳
  - インラインコード・URL・リンクが原文のまま残っていることを検証（崩れていればプレースホルダー方式で再翻訳）
  - 用語集（glossary）と直近の翻訳履歴（history）により用語を一貫化
  - 文体は常体（だ・である調、`form=plain`）
- 生成パラメータ: temperature=0（決定論的）

## 注意点

- 機械翻訳です。より正確な表現が必要であれば原文を参照してください。
- コード、ファイル名、URL、コマンドは英語のままです（コードブロック内は原文どおり）。
- 一部の指示文で敬体（です/ます）が混じることがあります（モデルの文体 drift）。
- レッスン05の図への相対パスが他レッスンと不整合だったため（元リポジトリでもリンク切れ）、`../diagrams/...` に統一して修正しています。
- モデルの重み（GGUF）と llama.cpp はこのフォルダには含んでいません。再生成する場合は、モデルを公式配布元（Hugging Face）からライセンスの条件に従って別途入手してください。

## ライセンス

- 本翻訳は原著の派生物であり、同じ条件（MIT License）で公開します。全文は `LICENSE` を参照してください。
- 原文: [pguso/agents-from-scratch](https://github.com/pguso/agents-from-scratch) — MIT License
  （Copyright (c) 2025 AI Agents from Scratch Contributors）
- `diagrams/`: 元リポジトリの図画像 — MIT License
- 翻訳に使用したモデル: PLaMo 3 Translate 8B — [PLaMo Community License](https://plamo.preferredai.jp/info/plamo-community-license-ja)
  - 個人利用・学習・非商用は自由。商用利用には条件あり。
  - **本翻訳文を用いて学習されたモデルには、PLaMo コミュニティライセンスの条件が適用されます**（同ライセンス第5条4項に基づく表示）。

## 再生成方法

> 注: 翻訳スクリプト（`translate.py` / `build_html.py`）とモデルは翻訳生成時の作業ディレクトリにあり、このフォルダには同梱していません。

```bash
# 1. モデルと llama.cpp は作業ディレクトリに配置済み
#    model/plamo-3-translate-8b-Q4_K_M.gguf
#    llama.cpp/build/bin/llama-server

# 2. サーバー起動
./llama.cpp/build/bin/llama-server -m model/plamo-3-translate-8b-Q4_K_M.gguf \
  --jinja --ctx-size 16384 --port 8090 --host 127.0.0.1 &

# 3. 翻訳実行（cache/ により途中から再開可能）
python3 translate.py --server http://127.0.0.1:8090
```
