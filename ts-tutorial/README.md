# AI Agents From Scratch 入門チュートリアル

C言語は読めるが、TypeScriptは初心者、という方向けの入門資料です。  
JavaScriptの基礎は扱わず、**TypeScriptの文法、Node.jsの実行環境、AIエージェントの概念**に絞ります。

## ファイル

- [00-start.md](00-start.md): 目的、準備、実行手順
- [01-typescript-basics.md](01-typescript-basics.md): C言語経験者向けのTypeScript基礎
- [02-node-and-libraries.md](02-node-and-libraries.md): Node.js、npm、使用ライブラリ
- [03-ai-agent-concepts.md](03-ai-agent-concepts.md): LLM、ツール、メモリ、ReActなど
- [04-first-example.md](04-first-example.md): `01_intro` のコードを順番に読む
- [05-learning-path.md](05-learning-path.md): 15個の例の学習順と理解ポイント

## 一番読みやすい形

[tutorial.html](tutorial.html) をブラウザで開くと、上記の内容を1ファイルにまとめたチュートリアルを読めます。

## 学習の進め方

1. `00-start.md` で準備する
2. `01-typescript-basics.md` でTypeScriptの雰囲気をつかむ
3. `03-ai-agent-concepts.md` でAIエージェントの全体像をつかむ
4. `04-first-example.md` と `examples/01_intro/intro.ts` を照らし合わせる
5. 各例の `CONCEPT.md` → `CODE.md` → 実行 → 小さな変更、の順で進める

モデルファイルやAPIキーが必要な例があります。詳細は [00-start.md](00-start.md) を参照してください。
