# コード解説: simple-agent.ts

このファイルでは、**関数呼び出し**について解説する。これは、LLMを単なるテキスト生成器から、ツールを用いてアクションを実行できるエージェントへと変貌させる中核的な機能である。

## コードのステップバイステップ解説

### 1. インポートとセットアップ（1〜7行目）

```typescript
import {defineChatSessionFunction, getLlama, LlamaChatSession} from "node-llama-cpp";
import {fileURLToPath} from "url";
import path from "path";
import {PromptDebugger} from "../../helper/prompt-debugger.ts";

const __dirname = path.dirname(fileURLToPath(import.meta.url));
const debug = false;
```

- **defineChatSessionFunction**: 呼び出し可能な関数を作成するための重要なインポート
- **PromptDebugger**: プロンプトのデバッグ用ヘルパー（最後に解説）
- **debug**: 詳細なログ出力を制御する

### 2. モデルの初期化と読み込み（9〜17行目）

```typescript
const llama = await getLlama({debug});
const model = await llama.loadModel({
    modelPath: path.join(
        __dirname,
        "../",
        "models",
        "Qwen3-1.7B-Q8_0.gguf"
    )
});
const context = await model.createContext({contextSize: 2000});
```

- Qwen3-1.7Bモデルを使用（関数呼び出しに適している）
- コンテキストサイズを明示的に2000トークンに設定

### 3. 時間変換用のシステムプロンプト（20〜23行目）

```typescript
const systemPrompt = `You are a professional chronologist who standardizes time representations across different systems.
    
Always convert times from 12-hour format (e.g., "1:46:36 PM") to 24-hour format (e.g., "13:46") without seconds 
before returning them.`;
```

**目的:**
- エージェントの役割と挙動を定義する
- 出力形式（24時間制、秒単位なし）を指示する
- 時刻表記の一貫性を確保する

### 4. セッションの作成（25〜28行目）

```typescript
const session = new LlamaChatSession({
    contextSequence: context.getSequence(),
    systemPrompt,
});
```

システムプロンプトを含む標準的なセッション。

### 5. ツール関数の定義（30〜39行目）

```typescript
const getCurrentTime = defineChatSessionFunction({
    description: "Get the current time",
    params: {
        type: "object",
        properties: {}
    },
    async handler(): Promise<string> {
        return new Date().toLocaleTimeString();
    }
});
```

**詳細解説:**

**説明:**
- この関数の役割をLLMに伝える
- LLMはこれを読み、いつ呼び出すかを判断する

**params:**
- 関数のパラメータを定義する（JSONスキーマ形式）
- `properties: {}` が空の場合は、パラメータは不要
- プロパティがない場合でも、型は「object」である必要がある

**handler:**
- 実際に実行されるJavaScript関数
- 現在時刻を文字列として返す（例: "1:46:36 PM"）
- async 可能（内部で await を使用）

### 関数呼び出しの仕組み

```
1. User asks: "What time is it?"
2. LLM reads: 
   - System prompt
   - Available functions (getCurrentTime)
   - Function description
3. LLM decides: "I should call getCurrentTime()"
4. Library executes: handler()
5. Handler returns: "1:46:36 PM"
6. LLM receives result as "tool output"
7. LLM processes: Converts to 24-hour format per system prompt
8. LLM responds: "13:46"
```

### 6. 関数の登録（41行目）

```typescript
const functions = {getCurrentTime};
```

- 利用可能なすべての関数を含むオブジェクトを作成する
- 複数の関数: `{getCurrentTime, getWeather, calculate, ...}`
- LLMはどの関数を呼び出すか選択できる

### 7. ユーザープロンプトの定義（42行目）

```typescript
const prompt = `What time is it right now?`;
```

ツールの使用が必要な質問。

### 8. 関数による実行（45行目）

```typescript
const a1 = await session.prompt(prompt, {functions});
console.log("AI: " + a1);
```

- **{functions}** によりLLMでツールが利用可能になる
- LLMは必要に応じて自動的に getCurrentTime を呼び出す
- レスポンスにはLLMが処理したツールの結果が含まれる

### 9. プロンプトコンテキストのデバッグ（49～55行目）

```typescript
const promptDebugger = new PromptDebugger({
    outputDir: './logs',
    filename: 'qwen_prompts.txt',
    includeTimestamp: true,
    appendMode: false
});
await promptDebugger.debugContextState({session, model});
```

**機能:**
- モデルに送信されたプロンプト全体を保存する
- LLMが認識する内容（関数定義を含む）をそのまま表示する
- モデルが関数を呼び出しているか否かをデバッグする際に有用
- `./logs/qwen_prompts_[timestamp].txt` に書き出す

### 10. クリーンアップ（58～61行目）

```typescript
session.dispose()
context.dispose()
model.dispose()
llama.dispose()
```

標準的なクリーンアップ。

## 解説する主要概念

### 1. 関数呼び出し（ツール利用）

これが「エージェント」たる所以である：

```
Without tools:          With tools:
LLM → Text only        LLM → Can take actions
                              ↓
                       Call functions
                       Access data
                       Execute code
```

### 2. 関数定義パターン

```typescript
defineChatSessionFunction({
    description: "What the function does",  // LLM reads this
    params: {                               // Expected parameters
        type: "object",
        properties: {
            paramName: {
                type: "string",
                description: "What this param is for"
            }
        },
        required: ["paramName"]
    },
    handler: async (params) => {            // Your code
        // Do something with params
        return result;
    }
});
```

### 3. パラメータ用JSONスキーマ

標準的なJSONスキーマを使用する：

```typescript
// No parameters
properties: {}

// One string parameter
properties: {
    city: {
        type: "string",
        description: "City name"
    }
}

// Multiple parameters
properties: {
    a: { type: "number" },
    b: { type: "number" }
},
required: ["a", "b"]
```

### 4. エージェントの意思決定

```
User: "What time is it?"
         ↓
    LLM thinks:
    "I need current time"
    "I see function: getCurrentTime"
    "Description matches what I need"
         ↓
    LLM outputs special format:
    {function_call: "getCurrentTime"}
         ↓
    Library intercepts and runs handler()
         ↓
    Handler returns: "1:46:36 PM"
         ↓
    LLM receives: Tool result
         ↓
    LLM applies system prompt:
    Convert to 24-hour format
         ↓
    Final answer: "13:46"
```

## ユースケース

### 1. 情報検索

```typescript
const getWeather = defineChatSessionFunction({
    description: "Get weather for a city",
    params: {
        type: "object",
        properties: {
            city: { type: "string" }
        }
    },
    handler: async ({city}) => {
        return await fetchWeather(city);
    }
});
```

### 2. 計算

```typescript
const calculate = defineChatSessionFunction({
    description: "Perform arithmetic calculation",
    params: {
        type: "object",
        properties: {
            expression: { type: "string" }
        }
    },
    handler: async ({expression}) => {
        return eval(expression); // (Be careful with eval!)
    }
});
```

### 3. データアクセス

```typescript
const queryDatabase = defineChatSessionFunction({
    description: "Query user database",
    params: {
        type: "object",
        properties: {
            userId: { type: "string" }
        }
    },
    handler: async ({userId}) => {
        return await db.users.findById(userId);
    }
});
```

### 4. 外部API

```typescript
const searchWeb = defineChatSessionFunction({
    description: "Search the web",
    params: {
        type: "object",
        properties: {
            query: { type: "string" }
        }
    },
    handler: async ({query}) => {
        return await googleSearch(query);
    }
});
```

## 期待される出力

実行時：

```
AI: 13:46
```

LLM：
1. 内部で getCurrentTime() を呼び出した
2. "1:46:36 PM" を取得した
3. 24時間表記に変換した
4. 秒を削除した
5. "13:46" を返した

## PromptDebuggerによるデバッグ

デバッグ出力には、関数スキーマを含むプロンプトの全文が表示される：

```
System: You are a professional chronologist...

Functions available:
- getCurrentTime: Get the current time
  Parameters: (none)

User: What time is it right now?
```

これにより以下の点をデバッグできる：
- モデルは関数を認識できたか？
- 説明は明確だったか？
- パラメータは想定通りだったか？

## AIエージェントにおいてこれが重要な理由

### エージェント = LLM + ツール

```
LLM alone:                    LLM + Tools:
├─ Generate text              ├─ Generate text
└─ That's it                  ├─ Access real data
                              ├─ Perform calculations
                              ├─ Call APIs
                              ├─ Execute actions
                              └─ Interact with world
```

### 複雑なエージェントの基盤

このシンプルな例は、以下のための基盤となる：
- **リサーチエージェント**：ウェブ検索、ドキュメント閲覧
- **コーディングエージェント**：コード実行、エラーチェック
- **パーソナルアシスタント**：カレンダー、メール、リマインダー
- **分析エージェント**：データベースクエリ、統計計算

すべては基本の関数呼び出しから始まる！

## ベストプラクティス

1. **明確な記述**: LLMはこれを基に呼び出しタイミングを判断する
2. **型安全性**: JSONスキーマを適切に使用する
3. **エラー処理**: ハンドラーでエラーを捕捉する
4. **文字列を返す**: LLMはテキストの処理に最も適している
5. **関数の目的を絞る**: 1つの関数につき明確な目的を1つにする

これが最小構成のエージェントだ：LLM 1つ + ツール 1つ + 適切な設定。
