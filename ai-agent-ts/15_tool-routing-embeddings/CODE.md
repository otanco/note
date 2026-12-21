# コード解説: `tool-routing-embeddings.ts`

この例では、1つの `getLlama()` インスタンスで**2つ**のGGUFモデル（**チャット**モデル（Qwen3）と**専用埋め込み**モデル（bge-small-en））を読み込む。`createEmbeddingContext()` を使用するのは埋め込みモデルのみである。

## 実行

```bash
npx tsx examples/15_tool-routing-embeddings/tool-routing-embeddings.ts
```

`models/` 配下に両方のファイル（[DOWNLOAD.md](https://github.com/pguso/ai-agents-from-scratch/blob/main/DOWNLOAD.md) を参照）が必要である：`Qwen3-1.7B-Q8_0.gguf` と `bge-small-en-v1.5-q8_0.gguf`。

---

## 1) 2つのルーティング関数：`scoreTools` と `selectToolKeys`

ルーティングロジックは、意図的に検証可能な2つの小さな関数に分割されている。これらを個別にユニットテストでき、一方を入れ替えてももう一方に影響を与えることはない。

**`scoreTools`** - クエリ対全例示、ツールごとのスコアを返す：

```typescript
function scoreTools(queryEmbedding: LlamaEmbedding, exemplarRows: ExemplarRow[]): Map<string, number> {
    const maxByTool = new Map<string, number>();
    for (const row of exemplarRows) {
        const sim = queryEmbedding.calculateCosineSimilarity(row.embedding);
        const prev = maxByTool.get(row.toolKey) ?? -Infinity;
        if (sim > prev) maxByTool.set(row.toolKey, sim);
    }
    return maxByTool; // Map<toolKey, maxCosineSimilarity>
}
```

各ツールには複数の例示文字列を設定できる。使用されるスコアは平均値ではなく、それらすべてにおける**最大値**である。強力な例示文字列が1つでも一致すれば、他の言い回しが外れていてもそのツールの競争力は維持される。これは後期インタラクション型検索モデルで採用されている「max-sim」戦略と同じである。

**`selectToolKeys`** - 上位k個のツールと固定済みツールを選択する：

```typescript
function selectToolKeys(scores: Map<string, number>, k: number, alwaysInclude: ReadonlySet<string>): Set<string> {
    const ranked = [...scores.entries()]
        .sort((a, b) => b[1] - a[1])
        .map(([key]) => key);

    const out = new Set(alwaysInclude);          // start with pinned tools
    for (const key of ranked) {
        if (out.size >= alwaysInclude.size + k) break;
        if (alwaysInclude.has(key)) continue;    // pinned tools don't use a slot
        out.add(key);
    }
    return out;
}
```

固定済みツールは優先的に追加され、検索スロットを消費**しない**。固定済みツールを1つ指定して `k=1` をリクエストした場合、合計2つのツールが返され、1つにはならない。

---

## 2) ツールカタログ（ITヘルプデスクツール12種）

各ツールは、説明、JSONスキーマ、およびハンドラーを持つ `defineChatSessionFunction` のエントリである。ハンドラーは定型のJSONを返すため、レッスンではビジネスロジックではなくルーティングに焦点を当てることができる。

```typescript
const checkVPNStatus = defineChatSessionFunction({
    description: "Check VPN client status, the active profile, and tunnel health for a user.",
    params: {
        type: "object",
        properties: {
            username: { type: ["string", "null"], description: "Username to look up, or null for the current user" },
        },
    },
    async handler(params) {
        const username = params.username ?? "current_user";
        return JSON.stringify({
            username,
            vpn_client: "Cisco AnyConnect 4.10",
            connected: false,
            last_connected: "2026-05-14T09:31:00Z",
            error: "Authentication timeout - check MFA token or try reconnecting",
            profile: "Corp-HQ",
        });
    },
});
```

`defineChatSessionFunction` は `params` からハンドラーのパラメータ型を推論するため、インターフェースを記述しなくても `params.username` は `string | null` 型となる。

**オプションパラメータはnull許容であり、省略ではない。** node-llama-cpp は `properties` 内のすべてのキーを必須として扱うため、`required` リストは効果を発揮せず、モデルは常にすべてのパラメータを埋める必要がある。したがって、`async handler({ username = "current_user" })` のようなデフォルト値が適用されることはない。代わりに、オプションパラメータでは `null` が許容され（`type: ["string", "null"]`）、説明によってモデルに `null` の意味を伝え、ハンドラーが `??` を用いて `null` をデフォルト値に置き換える。

12個のツールは、5つの異なる意味的クラスターを網羅している。クラスターが分かれていることは重要である。埋め込みの類似度によって分離されるため、ルーティングが機能するのである。

| クラスター | ツール |
|---|---|
| 接続性 | `checkNetworkConnectivity`, `checkVPNStatus` |
| システムの健全性 | `getSystemLogs`, `runDiagnostic`, `getHardwareInfo` |
| ストレージ / ソフトウェア | `checkDiskSpace`, `getInstalledSoftware` |
| アカウント / アクセス | `getUserAccount`, `resetPassword` |
| 運用 | `restartService`, `createSupportTicket`, `escalateToSpecialist` |

---

## 3) `EXEMPLARS` とコールドスタート時の埋め込み

`EXEMPLARS` は `{ toolKey, text }` ペア（`Exemplar` インターフェース）のフラットなリストであり、ツールごとに3通りの表現（計36通り）が用意されている：

```typescript
const EXEMPLARS: Exemplar[] = [
    // checkVPNStatus
    { toolKey: "checkVPNStatus", text: "remote tunnel to corporate network not establishing from outside office" },
    { toolKey: "checkVPNStatus", text: "VPN client shows disconnected even after entering valid credentials" },
    { toolKey: "checkVPNStatus", text: "AnyConnect auth keeps timing out when working remotely" },

    // getUserAccount
    { toolKey: "getUserAccount", text: "account suspended or locked in Active Directory after failed logins" },
    { toolKey: "getUserAccount", text: "verify user permissions and group membership in the directory" },
    { toolKey: "getUserAccount", text: "sign-in blocked, need to confirm account standing" },
    // ...
];
```

文字列はデモプロンプトから**コピーしたものではなく**、言い換え表現である。もしエグゼンプラーが実際のクエリとほぼ同一であれば、ルーティングは「魔法」のように見えるだろうが、それは意味的な汎化ではなく、逐語的な想起をテストすることになる。

起動時に、すべてのエグゼンプラーが一度埋め込み処理され、`ExemplarRow`（`toolKey`、`exemplarText`、およびその `LlamaEmbedding`）としてキャッシュされる：

```typescript
const exemplarRows: ExemplarRow[] = [];
for (const { toolKey, text } of EXEMPLARS) {
    const embedding = await embedContext.getEmbeddingFor(text);
    exemplarRows.push({ toolKey, exemplarText: text, embedding });
}
```

本番環境のサービスでは、これらのベクトルを永続化し、ツールカタログが変更されたときにのみ再構築する。

---

## 4) モデル設定：`llama` インスタンス1つ、モデル2つ

両モデルとも同じ `llama` ハンドル経由でロードされるが、それぞれに固有のコンテキストタイプが割り当てられている：

```typescript
const llama = await getLlama({ debug });

// Chat model - uses a LlamaChatSession
const chatModel = await llama.loadModel({ modelPath: CHAT_MODEL_PATH });
const chatContext = await chatModel.createContext({ contextSize: 4096 });
const session = new LlamaChatSession({
    contextSequence: chatContext.getSequence(),
    chatWrapper: new QwenChatWrapper({ thoughts: "discourage" }),
    systemPrompt: `You are a concise IT helpdesk assistant. ...`,
});

// Embedding model - uses createEmbeddingContext, not a chat context
const embedModel = await llama.loadModel({ modelPath: EMBED_MODEL_PATH });
const embedContext = await embedModel.createEmbeddingContext();
```

`QwenChatWrapper({ thoughts: "discourage" })` は、Qwen3モデルがツール呼び出し後の回答を内部の「thought」セグメント内に書き込むのを防ぎます。これを防がないと、`session.prompt()` が空文字列を返すことがあります。

---

## 5) `runWithRouting` - ルーティング + プロンプト + ロギング

各デモケースではこの関数を呼び出す。これによりパイプライン全体が実行され、可視化用に `routingLog` にレコードが追記される：

```typescript
async function runWithRouting(userPrompt: string, opts: RoutingOptions): Promise<void> {
    const { retrievalK, alwaysInclude = new Set(), label } = opts;

    // 1. Embed the live query
    const queryEmbedding = await embedContext.getEmbeddingFor(userPrompt);

    // 2. Score all tools and select the subset
    const scores = scoreTools(queryEmbedding, exemplarRows);
    const selectedKeys = selectToolKeys(scores, retrievalK, alwaysInclude);

    // 3. Print a ranked similarity table (top 6)
    const ranked = [...scores.entries()].sort((a, b) => b[1] - a[1]);
    for (const [key, sim] of ranked.slice(0, 6)) {
        const tick = selectedKeys.has(key) ? "✓" : " ";
        const bar = "█".repeat(Math.round(sim * 24)).padEnd(24);
        console.log(`  [${tick}] ${key.padEnd(28)} ${sim.toFixed(4)}  ${bar}`);
    }

    // 4. Pass only the selected subset to session.prompt
    const functions = pickFunctions(selectedKeys, allFunctions);
    const answer = await session.prompt(userPrompt, { functions, maxTokens: 1200, temperature: 0 });

    // 5. Reset history so each case is independent
    session.resetChatHistory();

    // 6. Store for visualization
    routingLog.push({ label, userPrompt, scores: Object.fromEntries(scores),
                      selectedKeys: [...selectedKeys], alwaysInclude: [...alwaysInclude],
                      retrievalK, answer: answer.trim() });
}
```

最後のデモケースの後、`writeToolRoutingVisualization(__dirname, { allKeys, routingLog })`（`helper/visualization-writers.ts` より）が、スクリプトの隣に `visualization.html` を書き出す。ケースごとに1タブずつ、類似度スコアと公開されたツールが表示される。

類似度テーブルが主要な学習用出力となる。`✓` マークは、LLMがそのターンで確認できるツールを正確に示す。それ以外のすべてのツールは、そのターンにおいてLLMにとって不可視である。

---

## 6) デモケース（コンソールを確認）

ケースは順に実行される。最初の4つでベースラインを確立し、ケース5と6では**同一のプロンプト**に異なるルーティングパラメータを適用することで、想起の失敗と、ピン留めによってそれがどのように解消されるかを示す：

```typescript
// Cases 1-2: single intent, k=1 - one tool cluster dominates
await runWithRouting(DEMO_VPN,    { retrievalK: 1, label: "Single intent - VPN failure ..." });
await runWithRouting(DEMO_LOCKED, { retrievalK: 1, label: "Single intent - locked account ..." });

// Cases 3-4: dual intent, k=2 - two clusters both needed
await runWithRouting(DEMO_CRASHING_PC,      { retrievalK: 2, label: "Dual intent - crashing PC ..." });
await runWithRouting(DEMO_DISK_AND_SOFTWARE, { retrievalK: 2, label: "Dual intent - disk full + software ..." });

// Case 5: dual intent, k=1 - recall failure: VPN dominates, account tool is cut
await runWithRouting(DEMO_VPN_AND_LOCKED_K1, {
    retrievalK: 1,
    label: "Dual intent - VPN + locked account, k=1: recall failure ...",
});

// Case 6: same prompt, k=1 + pinned getUserAccount - both intents covered without raising k
await runWithRouting(DEMO_VPN_AND_LOCKED_K1, {
    retrievalK: 1,
    alwaysInclude: new Set(["getUserAccount"]),
    label: "Dual intent - same query, k=1 + pinned getUserAccount ...",
});
```

| # | 意図 | k | ピン留め済み | 想定される公開ツール |
|---|---|---|---|---|
| 1 | VPN障害 | 1 | - | `checkVPNStatus` |
| 2 | アカウントロック | 1 | - | `getUserAccount` または `resetPassword` |
| 3 | PCクラッシュ | 2 | - | `getSystemLogs` + `runDiagnostic` |
| 4 | ディスク容量不足 + ソフトウェア | 2 | - | `checkDiskSpace` + `getInstalledSoftware` |
| 5 | VPN + アカウントロック | 1 | - | VPNのみ - **アカウントツールが欠落** |
| 6 | VPN + アカウントロック | 1 | `getUserAccount` | 両方カバー済み |

---

## 7) 破棄

リソースは依存関係の逆順で破棄される：

```typescript
session.dispose();
chatContext.dispose();
chatModel.dispose();
embedContext.dispose();
embedModel.dispose();
llama.dispose();
```
