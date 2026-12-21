# コード解説: error-handling.ts

このファイルでは、**エージェント型プログラム向けの包括的なエラーハンドリング**を実演している。具体的には、型付きのエラー分類体系、バックオフを伴うタイムアウトとリトライ、ツールの失敗シミュレーション、LLMパス失敗時の**デグレードモード**、およびオーケストレーション破綻時の**`AgentWorkflowError`**などが含まれる。**`node-llama-cpp`**とGGUFモデル（他のエージェント例と同じスタック）を用いてローカルで動作する。

**実行:** `npx tsx examples/11_error-handling/error-handling.ts`

---

## コードのステップバイステップ解説

### 1. インポート

```typescript
import crypto from "node:crypto";
import { defineChatSessionFunction, getLlama, LlamaChatSession } from "node-llama-cpp";
import { fileURLToPath } from "url";
import path from "path";
```

**処理内容:**
- **`crypto`** - 相関ID用のUUID (`randomUUID`) と、リトライ遅延用のジッター (`randomInt`)。
- **`node-llama-cpp`** - モデル、チャットセッション、およびツール用の **`defineChatSessionFunction`** の読み込み。
- **`url` / `path`** - ESモジュール内で **`__dirname`** を解決し、**`.gguf`** ファイルへのパスを結合する。

---

### 2. エラー分類

```typescript
class AppError extends Error { /* code, userMessage, retryable, details, cause */ }
class ValidationError extends AppError { /* VALIDATION_ERROR */ }
class LLMCallError extends AppError { /* LLM_CALL_FAILED; optional model */ }
class ToolExecutionError extends AppError { /* TOOL_EXECUTION_FAILED; toolName */ }
class AgentWorkflowError extends AppError { /* AGENT_WORKFLOW_FAILED; step */ }
```

**目的:**
- **`AppError`** - ログ、リトライ、およびユーザー向けテキスト用の統一形式：安定した **`code`**、安全な **`userMessage`**、構造化 **`details`**、オプションの **`cause`**。
- サブクラスでは適切なデフォルト値が設定されている（例：バリデーションはリトライ不可。ツールも **`retryable: true`** を指定しない限り、多くの場合リトライ不可）。
- **`AgentWorkflowError`** は、オーケストレーションレベルの失敗用に **`step`**（例：`policy_guard`、`resolve_user_profile`）を追加する。ソースコード内のコメントでは、この単一のクラスが小規模なデモにおいてポリシー／ワークフロー／システム形式のエラーをどのように代替できるかが説明されている。

---

### 3. `sleep`

シンプルな `Promise` ベースの遅延処理。**`withRetries`** の試行間や、擬似的な「ネットワーク」ツール内で使用される。

---

### 4. `withTimeout`

実際の処理とタイマーの間で **`Promise.race`** を使用する。タイムアウト時には、コード **`TIMEOUT`**、**`retryable: true`**、および **`details: { label, ms }`** を持つ **`AppError`** をリジェクトする。タイマーは **`finally`** でクリアされる。

処理は **`AbortSignal`** を受け取る関数として渡され、タイムアウト時にそのシグナルが発火する：

```typescript
await withTimeout(
  (signal) => session.prompt(prompt, { functions, maxTokens: 1000, budgets: { thoughtTokens: 400 }, signal }),
  timeoutMs,
  "LLM prompt",
);
```

レースだけでは*待機*が止まるだけで、負けたPromiseは実行され続ける。`LlamaChatSession` は一度に1つのプロンプトを実行するため、シグナルがないと、リトライはタイムアウトした生成処理の後ろにキューされ、`maxTokens` を使い切るまで待機することになり、その古いやり取りがチャット履歴に残ってしまう。シグナルがあれば、タイムアウトしたプロンプトが停止し、セッションが解放されてリトライが可能になる。

`budgets.thoughtTokens` は、Qwen3が回答する前に思考に使用できる時間に上限を設ける。これがない場合、思考によって `maxTokens` をすべて消費してしまい、プロンプトが空文字列を返すことになる。この例では、それが `LLM returned empty output` として報告され、デグレードモードに移行することになる。

**重要な理由：** ハングする可能性のあるあらゆるLLMやツール呼び出しには上限を設けるべきである。そうすることで、エージェントが永遠に停止することなく復旧できるようになる。また、タイムアウトは単に処理を放棄するのではなく、その処理をキャンセルすべきである。

---

### 5. `normalizeUnknownError`

スローされた値がすでに **`AppError`** である場合は、そのまま返す。そうでない場合は、**`UNKNOWN_ERROR`**（リトライ不可）でラップし、元の名前/メッセージを **`details`** に格納し、**`cause`** に元のエラーを設定する。

**重要な理由：** キャッチブロックでは **`Error`** や文字列、あるいはライブラリ固有の型を受け取ることが多い。正規化を行うことで、**`retryOn`** や **`formatUserFacingError`** の挙動を予測可能にできる。

---

### 6. `classifyError`

**`normalizeUnknownError`** を呼び出し、**`{ error, retryable, type }`** を返す。ここで **`type`** は **`error.code`** である。

**重要な理由：** **`promptLLM`**、**`runAgent`**、**`withRetries`** の各述語で **`instanceof`** チェックを繰り返すのではなく、「リトライするか？」を一箇所で判断できるためである。

---

### 7. `isRetryable`

**`classifyError(err).retryable`** を返す。**`withRetries`** の **デフォルト** の **`retryOn`** として使用される。

---

### 8. `jitteredBackoffDelay`

**`maxDelayMs`** を上限とする指数関数的な遅延に、**`crypto.randomInt`** による **ランダムなジッター** が加わるため、多くのクライアントが一斉にリトライすることはない。

---

### 9. `withRetries`

**`fn`** を最大 **`retries + 1`** 回まで実行する。失敗後、試行回数が残っており、かつ **`retryOn(err)`** が true であれば、(**`sleep`** + **`jitteredBackoffDelay`**) 待機し、**`[retry]`** をログに出力して再試行する。それ以外の場合は **`lastErr`** をスローする。

---

### 10. `formatUserFacingError`

デモで「ユーザー」に表示される文字列（**`userMessage`** に **`(Reference: <correlationId>)`** を付加したもの）、またはエラーが **`AppError`** でなかった場合の汎用的なフォールバック文字列を生成する。

---

### 11. `printAgentWorkflowErrorBanner`

**`AgentWorkflowError`** がキャッチされると、ステップ、コード、相関ID、メッセージ、**`details`**、および **`cause`** の簡潔な要約を枠付きで **stderr** に出力する。1行の **`[agent_error]`** JSONログを補完するものである。

---

### 12. `SIMULATION` と擬似ツール

```typescript
const SIMULATION = {
  forceNotFound: new Set(["u_999"]),
  forcePrimaryAndFallbackFail: new Set(["u_777"]),
};
```

**`fetchUserFromPrimary`** - レイテンシをシミュレートする。**`u_999`** は再試行不可能な「not found」、**`u_777`** は常に再試行可能なプライマリ障害（デモ用）、それ以外は約20%の確率でランダムな一過性の障害が発生する。成功時は **`source: "primary"`** を持つプロファイルを返す。

**`fetchUserFromFallback`** - 低忠実度のプロファイル。**`u_777`** では例外をスローし、**プライマリ > フォールバック** のチェーンで **`AgentWorkflowError`** を決定論的に発生させる。

---

### 13. モデルとセッションの初期化

**`simple-agent.ts`** と同様のパターン：**`getLlama`**、**`loadModel`**（**`models/Qwen3-1.7B-Q8_0.gguf`** へのパス）、**`createContext`**、およびモデルにツール経由でユーザーを取得できることを指示する**システムプロンプト**を備えた **`LlamaChatSession`**。

---

### 14. ツールの登録

2つの **`defineChatSessionFunction`** ラッパーが、JSONスキーマの **`userId`** を用いて **`fetchUserFromPrimary`** と **`fetchUserFromFallback`** を呼び出す。**`functions`** は **`session.prompt`** に渡され、これによりLLMがツールを名前で呼び出せるようになる。

---

### 15. `promptLLM`

**`session.prompt`** を **`withTimeout`**、**`withRetries`** 、および相関関係を考慮したエラー処理でラップする：

- 空のトリム済みレスポンス > **`LLMCallError`**（再試行可能）。
- **`catch`**: **`classifyError`**; **`ToolExecutionError`** / **`LLMCallError`** をそのまま再スローする。それ以外の場合は、正規化された失敗が **`TIMEOUT`** であった場合に限り、**`retryable`** 属性を持つ **`LLMCallError`** となる（**`cause`** は保持される）。
- **`retryOn`**: **`(err) => classifyError(err).retryable`**。

---

### 16. `runDegradedProfileResolution`

LLMパスが **`LLMCallError`** で失敗した後、LLMを**介さずに**実行する：

1. **`SKIP_LLM_DEGRADED`** の一致箇所またはフリーテキストから **`u_<digits>`** を抽出する。抽出できない場合は **`ValidationError`** とする。
2. プライマリに **`withRetries`** + **`withTimeout`** を適用し、**`retryOn`** は **retryable** な **`ToolExecutionError`** に対してのみ適用する。
3. プライマリが依然として再試行可能なツールエラーで失敗した場合、**`fetchUserFromFallback`** を試みる。フォールバックが **`AgentWorkflowError`** をスローした場合、**`resolve_user_profile`**（**`cause`** = フォールバックエラー）とする。
4. **「Model unavailable; answered via deterministic fallback.」** を接頭辞とした簡潔な箇条書き形式の回答を返す。

---

### 17. `runAgent`

**フロー:**

1. **`correlationId = crypto.randomUUID()`**。
2. 入力が空 > **`ValidationError`**。
3. テキストに **`u_demo_workflow`** が含まれる > **`AgentWorkflowError`** (**`policy_guard`**) - 検証後のデモガード。
4. **`SKIP_LLM_DEGRADED u_<digits>`** > モデルを呼び出さずに **`LLMCallError`** を強制発生させる（決定論的なデグレードデモ）。
5. それ以外は **`promptLLM`**。成功 > **`{ ok: true, output }`**。
6. **`catch`** は **`LLMCallError`** のみ対象 > **`[degraded_mode]`** をログ出力し、**`runDegradedProfileResolution`** を呼び出し、デグレードされた出力とともに **`ok: true`** を返す。
7. その他のエラーは外側の **`catch`** に伝播する：**`classifyError`**、**`AgentWorkflowError`** の場合はオプションで **`printAgentWorkflowErrorBanner`**、**`console.error("[agent_error]", …)`**、**`{ ok: false, output: formatUserFacingError(...) }`** を返す。

---

### 18. デモループとクリーンアップ

**`inputs`** は、固定の文字列セット（正常系、**`u_999`**、**`u_demo_workflow`**、**`SKIP_LLM_DEGRADED u_777`**、空）を実行する。各イテレーションで **`USER:`**、**`runAgent`** を出力し、続いてアシスタントのテキストまたはエラーテキストを表示する。

**破棄:** **`session`**、**`context`**、**`model`**、**`llama`** - ローカル/ネイティブバインディングにおいて重要。

---

## 解説する主要概念

### 1. 型エラー + 安定したコード

ダッシュボードとアラートは **`code`** でグループ化できる。ユーザーが **`details`** や、スタックのみの **`userMessage`** および **参照ID** を目にすることはない。

### 2. 分類してから再試行

**`normalizeUnknownError` > `classifyError` > `retryable`** により、**`withRetries`** と **`promptLLM`** の間で、何をもって一過性とみなすかの整合性が保たれる。

### 3. タイムアウト > 再試行 > フォールバック > 劣化モード

**`withTimeout`** は待機時間を制限する。**`withRetries`** は不安定なLLMやツールに対応する。**`runDegradedProfileResolution`** は、LLMパスが利用不能だがツールで作業を完了できる場合の**決定論的**なパスである。

### 4. `AgentWorkflowError` とツールエラー

**ツール**は **`ToolExecutionError`** をスローする。**ポリシー**がブロックした場合や、オーケストレートされた劣化フローにおいて **プライマリ + フォールバック** がともに失敗した場合、表面化されるエラーは **`AgentWorkflowError`** となり、**`cause`** が内部の失敗箇所を指す。

---

## 期待される出力（代表例）

スクリプトを実行すると、区切り線、**`USER:`** 行、および **`ASSISTANT:`** または **`ASSISTANT (error):`** のいずれかが表示される。**`u_demo_workflow`** および **`SKIP_LLM_DEGRADED u_777`**（フォールバックが失敗した場合）では、**stderr** に **AGENT WORKFLOW FAILED** バナーと **`[agent_error]`** JSON が表示される。リトライまたは劣化パスが発動すると、**`[retry]`** および **`[degraded_mode]`** の行が表示される。

正確な文言は若干異なる（例：最初のプロンプトに対するLLMの出力はモデルによって異なる）。

---

## ベストプラクティス

1. LLMおよびツール呼び出しの**時間制限**（**`withTimeout`**）。
2. **一時的な失敗のみを再試行**し、検証エラーが盲目的に再試行されないよう **`classifyError`**（または同等の機能）を使用する。
3. 同期的な再試行を避けるため、**ジッター**バックオフを適用する。
4. ユーザーに見えるすべてのエラーおよび構造化ログに**相関ID**を付与する。
5. オペレーターログ（**`[agent_error]`**、バナー）を、エンドユーザーに表示する内容（**`formatUserFacingError`**）から**分離**する。
6. スクリプト終了時にネイティブ/モデルリソースを**破棄**する。

---

## AIエージェントにおいてこれが重要な理由

エージェントは **LLM + ツール + オーケストレーション** を積み重ねた構成となっている。障害はどのレイヤーからでも発生し得る。分類体系や区分がなければ、**すべてを再試行**する（非効率）か、あるいは **何も再試行しない**（脆弱）かのどちらかになる。本例では、**単一呼び出しのエラー**から **ワークフローレベル**の **`AgentWorkflowError`** に至る、最小限ながらも完全なパスを示しており、サーキットブレーカーや本格的なテレメトリ、本番環境向けのポリシータイプへと移行するための明確なアップグレードパスを提示している。
