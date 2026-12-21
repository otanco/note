# 概念：関数呼び出しとツール利用

## 概要

関数呼び出しにより、LLMはテキスト生成器から、アクションを実行し世界と相互作用できるエージェントへと変貌する。

## エージェントを構成する要素とは？

```
Text Generator              Agent
──────────────             ──────
LLM → Text only            LLM + Tools → Can act
```

**関数呼び出し**により、LLMはあらかじめ定義された関数を呼び出してデータにアクセスしたり、単独では実行できない操作を行ったりできるようになる。

## 核心となる考え方

```
User: "What time is it?"
       ↓
LLM thinks: "I need current time"
       ↓  
LLM calls: getCurrentTime()
       ↓
Tool returns: "1:46:36 PM"
       ↓
LLM responds: "It's 13:46"
```

これが主体性――単に「言う」のではなく、「実行する」能力である。

## 仕組み

### 1. 関数の定義

```typescript
getCurrentTime = {
  description: "Get the current time",
  handler: () => new Date().toLocaleTimeString()
}
```

### 2. LLMが利用可能なツールを認識する

```
Available functions:
- getCurrentTime: "Get the current time"
- getWeather: "Get weather for a city"  
- calculate: "Perform math"
```

### 3. LLMが使用タイミングを判断する

```
"What time?" → getCurrentTime() ✓
"What's 5+5?" → calculate() ✓
"Tell a joke" → No tool needed
```

## 実世界での活用事例

**パーソナルアシスタント**: カレンダー、メール、リマインダー
**リサーチエージェント**: ウェブ検索、ドキュメント閲覧
**コーディングアシスタント**: ファイル操作、コード実行
**データアナリスト**: データベースクエリ、計算

ツール数が多い場合、毎回全カタログを送信するとコンテキストが浪費され、誤ったツール呼び出しが増える可能性がある。チャットモデルが動作する前に、小規模な埋め込みと例示による事前フィルタリングを行う方法については、[例15：埋め込みを用いたツールルーティング](../15_tool-routing-embeddings/CONCEPT.md)を参照されたい。

## 重要なポイント

関数呼び出しは、AIエージェントを実現する「まさに」中核となる機能だ。これがなければ、LLMは話すしかできない。これがあれば、行動できる。

これは、あらゆる現代的なエージェントシステムの基盤である。
