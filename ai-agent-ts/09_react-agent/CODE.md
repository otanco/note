# コード解説: react-agent.ts

この例では、ツールを用いた多段階の問題解決に有効な手法である**ReActパターン**（Reasoning + Acting）を実装している。

## ReActとは？

ReAct = **Rea**soning + **Act**ing

エージェントは以下の動作を交互に行う：
1. **思考**（何をすべきか検討する）
2. **実行**（ツールを使用する）
3. **観測**（ツールの結果を確認する）
4. 問題が解決するまで繰り返す。

## 主要構成要素

### 1. ReActシステムプロンプト（20～52行目）

```typescript
const systemPrompt = `You are a mathematical assistant that uses the ReAct approach.

CRITICAL: You must follow this EXACT pattern:

Thought: [Explain what calculation you need]
Action: [Call ONE tool]
Observation: [Wait for result]
Thought: [Analyze result]
Action: [Call another tool if needed]
...
Thought: [Once you have all information]
Answer: [Final answer and STOP]
```

**主要な指示：**
- 明示的なステップバイステップのパターン
- 一度に1回のツール呼び出し
- 最終的な回答が出るまで継続
- 「Answer:」の後に停止

### 2. 計算ツール（60～159行目）

4つの基本算術演算：

```typescript
const add = defineChatSessionFunction({...});
const multiply = defineChatSessionFunction({...});
const subtract = defineChatSessionFunction({...});
const divide = defineChatSessionFunction({...});
```

各ツール：
- 2つの数値 (a, b) を受け取る
- 演算を実行する
- 呼び出しをログに記録する
- 結果を文字列として返す

### 3. ReActエージェントループ（164～212行目）

```typescript
const FINAL_ANSWER = /^\s*Answer:\s*(.+)$/im;

async function reactAgent(userPrompt: string, maxIterations: number = 10): Promise<string> {
    session.resetChatHistory();  // each question starts fresh

    let iteration = 0;
    
    while (iteration < maxIterations) {
        iteration++;
        
        // Prompt the LLM
        const response = await session.prompt(
            iteration === 1 ? userPrompt : "Continue your reasoning.",
            {
                functions,
                maxTokens: 300,
                onTextChunk: (chunk) => {
                    process.stdout.write(chunk);  // Stream output
                    currentChunk += chunk;
                }
            }
        );
        
        // Check if final answer reached
        const finalAnswer = response.match(FINAL_ANSWER);
        if (finalAnswer) {
            return finalAnswer[1].trim();
        }
    }
    return "Could not complete reasoning within iteration limit.";
}
```

**動作原理：**
1. 最大反復回数回までループ
2. 初回反復時：ユーザーの質問を送信
3. 以降の反復時：続行を促す
4. 出力をリアルタイムでストリーミング
5. 行が "Answer:" で始まる時点で停止 － Thought 内の "answer" という単語はカウントしない
6. 最終的な回答テキストを返す（呼び出し元がこれを出力する）

各呼び出しは `session.resetChatHistory()` から始まるため、ある質問の推論やツールの結果が次の質問に漏れることはない。

### 4. クエリ例（215～220行目）

```typescript
const queries: string[] = [
    "A store sells 15 items Monday at $8 each, 20 items Tuesday at $8 each, 
     10 items Wednesday at $8 each. What's the average items per day and total revenue?"
];
```

複数の計算を要する複雑な問題：
- 15 × 8
- 20 × 8
- 10 × 8
- 結果を合計
- 平均を算出
- 回答をフォーマット

## ReActのフロー

### 実行例

```
USER: "A store sells 15 items at $8 each and 20 items at $8 each. Total revenue?"

Iteration 1:
Thought: First I need to calculate 15 × 8
Action: multiply(15, 8)
Observation: 120

Iteration 2:
Thought: Now I need to calculate 20 × 8
Action: multiply(20, 8)
Observation: 160

Iteration 3:
Thought: Now I need to add both results
Action: add(120, 160)
Observation: 280

Iteration 4:
Thought: I have the total revenue
Answer: The total revenue is $280
```

「Answer:」が検出されたため、**ループが停止する**。

## ReActが機能する理由

### 従来の手法（失敗）

```
User: "Complex math problem"
LLM: [Tries to calculate in head]
→ Often wrong due to arithmetic errors
```

### ReAct手法（成功）

```
User: "Complex math problem"
LLM: "I need to calculate X"
  → Calls calculator tool
  → Gets accurate result
  → Uses result for next step
  → Continues until solved
```

## 主要概念

### 1. 明示的な推論
エージェントは「思考過程を示す」必要がある：

```
Thought: What do I need to do?
Action: Do it
Observation: What happened?
```

### 2. 各ステップでのツール利用

```
Don't calculate: 15 × 8 = 120 (may be wrong)
Do calculate: multiply(15, 8) → 120 (always correct)
```

### 3. 反復的な問題解決

```
Complex Problem → Break into steps → Solve each step → Combine results
```

### 4. 自己修正
エージェントは不適切な結果を認識し、再試行できる：

```
Thought: That doesn't look right
Action: Let me recalculate
```

## デバッグ出力

コードにはPromptDebugger（228～234行目）が含まれている：

```typescript
const promptDebugger = new PromptDebugger({
    outputDir: './logs',
    filename: 'react_calculator.txt',
    includeTimestamp: true
});
await promptDebugger.debugContextState({session, model});
```

デバッグ用に、プロンプトの全履歴をログに保存する。

## 期待される出力

`gpt-oss-20b` の場合、実行例は以下のようになる（代表例）：

```
======================================================================
USER QUESTION: A store sells 15 items on Monday at $8 each, ...
======================================================================

--- Iteration 1 ---

   🔧 TOOL CALLED: add(15, 20)
   📊 RESULT: 35

   🔧 TOOL CALLED: add(35, 10)
   📊 RESULT: 45

   🔧 TOOL CALLED: divide(45, 3)
   📊 RESULT: 15

   🔧 TOOL CALLED: multiply(45, 8)
   📊 RESULT: 360

   (No output generated this iteration)

--- Iteration 2 ---

   (No output generated this iteration)

--- Iteration 3 ---
Answer: The average number of items sold per day is 15, and the total revenue is $360.

======================================================================
FINAL ANSWER REACHED
======================================================================

RESULT: The average number of items sold per day is 15, and the total revenue is $360.
```

教科書の「思考/行動/観察」のトレースと異なる点が2つある：

- **推論内容は出力されない。** gpt-ossは思考を別チャネルで保持するため、`Thought:` 行はストリーミングテキストに表示されない。表示されるのはツール呼び出しである。
- **1つの `session.prompt` 内で複数のツール呼び出しが行われることがある。** node-llama-cppは関数呼び出しループ自体を実行するため、1回のイテレーションにすべてのステップが含まれることがあり、表示される `Answer:` 行は1〜2回の「Continue」プロンプトの後に現れることがある。そのため、このループでは数回のイテレーションが許容されている。

正解は、1日平均15件、総収益360ドルである。

## これが重要な理由

### 複雑なタスクへの対応
- 多段階の推論
- 正確な計算
- 自己修正
- 透明性の高いプロセス

### 現代のエージェントの基盤
このパターンは以下を支えている：
- LangChainエージェント
- AutoGPT
- BabyAGI
- ほとんどの本番用エージェントフレームワーク

### 可視化可能な推論
「ブラックボックス」型のLLMとは異なり、以下が確認できる：
- エージェントが何を考えているか
- どのツールを使用しているか
- なぜ意思決定を行うか
- どこで失敗する可能性があるか

## ベストプラクティス

1. **明確なシステムプロンプト**: 正確なパターンを定義する
2. **1アクションにつき1ツール**: 操作を組み合わせない
3. **イテレーションを制限**: 無限ループを防ぐ
4. **出力をストリーミング**: 進捗を表示する
5. **徹底的にデバッグ**: PromptDebuggerを使用する

## 比較

```
Simple Agent vs ReAct Agent
────────────────────────────
Single prompt/response      Multi-step iteration
One tool call (maybe)       Multiple tool calls
No visible reasoning        Explicit reasoning
Works for simple tasks      Handles complex problems
```

これは、高性能なAIエージェントを構築するための最先端のパターンだ！
