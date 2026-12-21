# コード解説: `chain-of-thought.ts`

この解説では、CoTの各フェーズをファイル内の実際の関数に対応付けている。

## 実行

```bash
npx tsx examples/14_chain-of-thought/chain-of-thought.ts
```

---

## 1) セットアップ：モデル、入力ケース、スキーマ

ファイルの先頭：

- `RETURN_CASE` は顧客リクエストを定義する。
- `RETURN_POLICY` は厳格なビジネス制約を定義する。
- `factsSchema`、`redFlagsSchema`、`legitimacySchema`、`policySchema`、`decisionSchema` は、各フェーズのJSONコントラクトを定義する。
- `ReturnCase`、`ReturnPolicy`、`FactsResult`、`RedFlagsResult`、`LegitimacyResult`、`PolicyResult`、`DecisionResult` などのインターフェースは、入力データと各フェーズが返すJSONを記述する。
- `promptJson<T>(schema, userText)` は、以下を行う共通ユーティリティである：
  - チャット履歴をリセットし、
  - スキーマ文法を適用し、
  - JSONを安全にパースおよび修復する。

これにより、各フェーズの関数に厳格な出力形式が規定される。

各フェーズのプロンプトにあるJSONサンプルは、フィールドとその許容値（`"<approve | reject | manual_review>"`、`<0-10, one decimal>`）を示すものであり、具体的な回答を示すものではない。小規模なモデルは具体的なサンプル値をコピーするため、`"policy_outcome": "manual_review"` や `"fraud_score": 6.0` を含むサンプルでは、あらゆるケースでまさにその結果とスコアが出力される。文法によって、形式と列挙型がすでに強制されている。

```typescript
const RETURN_CASE: ReturnCase = {
    request_id: "RET-2026-0414",
    claimed_reason: "Right ear cup has intermittent sound dropouts",
    claim_timing_days_after_delivery: 23,
    order_value_eur: 189.0
    // ...
};

const RETURN_POLICY: ReturnPolicy = {
    return_window_days: 30,
    max_high_value_returns_12m_before_manual_review: 2,
    mandatory_manual_review_amount_eur: 250
};

async function promptJson<T>(schema: GbnfJsonObjectSchema, userText: string): Promise<T> {
    session.resetChatHistory();
    const grammar = await llama.createGrammarForJsonSchema(schema);
    const raw = await session.prompt(userText, { grammar, maxTokens: 1400, temperature: 0.2 });
    return JsonParser.parse<T>(raw, { debug, expectObject: true, repairAttempts: true });
}
```

---

## 2) フェーズ 1 (Facts): `extractFacts()`

`extractFacts(returnCase)` は以下を要求する：

- 明示的な事実のみ、
- スコアリングなし、
- 判定なし。

以下を返す：

- `extracted_facts`
- `missing_information`

これにより、リスク推論が始まる前の早期バイアスを防ぐことができる。

```typescript
async function extractFacts(returnCase: ReturnCase): Promise<FactsResult> {
    return promptJson<FactsResult>(
        factsSchema,
        `Phase 1 of 5: FACTS ONLY.
Extract facts from the return request without evaluation, suspicion, or judgment.
Do not infer intent. Do not score. Just capture what is explicitly known.

Return request JSON:
${JSON.stringify(returnCase, null, 2)}`
    );
}
```

---

## 3) フェーズ 2 (レッドフラッグ): `screenRedFlags()`

`screenRedFlags(returnCase, facts)` は、固定のチェックポイントを用いて明示的な不正検知を行う。

出力：

- `present/not_present/unclear` を含む `checkpoints[]`
- `fraud_score`
- `fraud_rationale`

重要なのは、単なる最終スコアではなく、チェックリストの網羅性である。

```typescript
async function screenRedFlags(returnCase: ReturnCase, facts: FactsResult): Promise<RedFlagsResult> {
    return promptJson<RedFlagsResult>(
        redFlagsSchema,
        `Phase 2 of 5: RED FLAG SCREENING.
Evaluate potential fraud indicators one by one.

Use these checkpoints:
1) Frequent recent return behavior
2) High-value return pattern
3) Inconsistent payment/shipping identity
4) Weak or missing defect evidence
5) Timing pattern that looks strategic
6) Account behavior anomaly`
    );
}
```

---

## 4) フェーズ 3 (正当性): `assessLegitimacy()`

`assessLegitimacy(returnCase, facts)` は、顧客側の主張を構築する：

- 妥当な欠陥指標、
- 公平性／コンテキスト要因、
- 裏付けとなる証拠の質。

出力：

- `customer_supporting_points[]`
- `legitimacy_score`
- `legitimacy_rationale`

このフェーズがないと、あらゆる境界事例においてリスク論拠が支配的になりがちである。

```typescript
async function assessLegitimacy(returnCase: ReturnCase, facts: FactsResult): Promise<LegitimacyResult> {
    return promptJson<LegitimacyResult>(
        legitimacySchema,
        `Phase 3 of 5: LEGITIMACY VIEW.
Now build the customer-side case.
List reasons why this may be a legitimate return.
Do not reference fraud score. Focus on fairness and plausible product failure.`
    );
}
```

---

## 5) フェーズ 4 (ポリシー): `checkPolicy()`

`checkPolicy(returnCase, policy, redFlags, legitimacy)` は厳格なルールを適用する：

- 戻り値のウィンドウ
- 値の閾値
- 履歴返却のトリガー

出力：

- `policy_checks[]` 内のルールごとのステータス
- `policy_outcome` (`approve`, `reject`, `manual_review`)

これは分析と実行の間のガバナンスゲートである。

```typescript
async function checkPolicy(
    returnCase: ReturnCase,
    policy: ReturnPolicy,
    redFlags: RedFlagsResult,
    legitimacy: LegitimacyResult
): Promise<PolicyResult> {
    return promptJson<PolicyResult>(
        policySchema,
        `Phase 4 of 5: POLICY CHECK.
Apply policy strictly. Do not invent rules.

Policy JSON:
${JSON.stringify(policy, null, 2)}

Fraud score: ${redFlags.fraud_score}
Legitimacy score: ${legitimacy.legitimacy_score}`
    );
}
```

---

## 6) フェーズ 5 (意思決定): `makeDecision()`

`makeDecision(...)` は、それまでのすべてのフェーズを経て初めて意思決定を行うことができる。

出力：

- `final_decision`
- `confidence`
- `decision_reasoning`
- `customer_message`
- `internal_note`

プロンプトでは競合処理（例：不正 6/10 対 正当性 7/10）について明示的に言及しているため、結果ではポリシーがいかにしてその緊張関係を解消するかを説明しなければならない。

```typescript
async function makeDecision(
    returnCase: ReturnCase,
    phase1Facts: FactsResult,
    redFlags: RedFlagsResult,
    legitimacy: LegitimacyResult,
    policyResult: PolicyResult
): Promise<DecisionResult> {
    return promptJson<DecisionResult>(
        decisionSchema,
        `Phase 5 of 5: FINAL DECISION.
You can decide only now. Use all prior phases.
Explain trade-offs clearly. If conflict exists (e.g., fraud 6/10 vs legitimacy 7/10),
show how policy resolves it.`
    );
}
```

---

## 7) オーケストレーションフロー: `runChainOfThoughtReturnDecision()`

メインコントローラーは、各フェーズを厳密な順序で実行する：

1. 事実
2. レッドフラッグ
3. 正当性
4. ポリシーチェック
5. 最終決定

その後、簡潔なレポートを出力し、以下を介してブラウザ向けの可視化を表示する：

- `writeCoTReturnVisualization(...)`

これにより、コアファイルをCoTロジックに特化させることができる。

```typescript
async function runChainOfThoughtReturnDecision(
    returnCase: ReturnCase,
    policy: ReturnPolicy
): Promise<ChainOfThoughtResult> {
    const facts = await extractFacts(returnCase);
    const redFlags = await screenRedFlags(returnCase, facts);
    const legitimacy = await assessLegitimacy(returnCase, facts);
    const policyResult = await checkPolicy(returnCase, policy, redFlags, legitimacy);
    const decision = await makeDecision(returnCase, facts, redFlags, legitimacy, policyResult);

    writeCoTReturnVisualization(__dirname, {
        returnCase, policy, facts, redFlags, legitimacy, policyResult, decision
    });
}
```

---

## 8) モデルクラスに応じた実装の調整

現在のコードでは `Qwen3-1.7B-Q8_0.gguf` を使用しており、これは推論モデルとしても非推論モデルとしても動作する。5段階のスキャフォールディングはどちらのクラスでも動作するように設計されているが、チューニングの方法は異なる。

この区別の概念的な側面については、[CONCEPT.md](CONCEPT.md) の「推論ありのCoT vs 推論なしのLLM」セクションを参照されたい。

### 現在のコードが前提としていること

- 内部的に推論を行う場合と行わない場合があるハイブリッドモデル。
- `promptJson(...)` によるフェーズごとのJSONスキーマ。
- 低い `temperature` (0.2) と、フェーズごとの余裕のある `maxTokens` 予算。
- `session.resetChatHistory()` による、フェーズごとの独立したチャット履歴。

これは、読者に特定のモデルのダウンロードを強いることなく例が動作するよう、意図的に中間的な設定としている。

### 非推論モデルのチューニング

内部推論機能を持たないベースモデルやチャットモデル（Llama-3 chat、Phi、Mistral-instruct、`thoughts: "discourage"` を指定したQwen3）に差し替えた場合：

```typescript
const raw = await session.prompt(userText, {
    grammar,
    maxTokens: 1800,
    temperature: 0.1
});
```

- `temperature` をさらに下げる（0.05 - 0.15）。境界的なケースでは、クリエイティブなサンプリングによって性能が著しく低下する。
- フェーズごとの `maxTokens` を増やす。モデルがスコアを確定させる前に、JSON内で「自問自答」するための余裕が必要な場合が多い。
- スキーマを厳格に保つ。広範な自由形式のフィールドは避け、列挙型、固定長配列、または短い範囲指定文字列に置き換える。
- フェーズのプロンプトに明示的な例を追加する（「Example checkpoint: { check, status, evidence }」）。非推論モデルは、抽象的な仕様よりもフォーマット例をはるかに速く把握する。

### 推論モデルのチューニング

推論向けにチューニングされたモデル（o3、DeepSeek-R1、`thoughts: "auto"` を指定したQwen3、API経由のClaude Extended Thinking）に差し替えた場合：

```typescript
const raw = await session.prompt(userText, {
    grammar,
    maxTokens: 900,
    temperature: 0.3
});
```

- フェーズのプロンプトを短縮する。モデルはすでに内部的に推論を行っており、冗長な指示はノイズとなる。
- 純粋に構造的なフェーズ（Facts、Policy Check）では `maxTokens` を下げる。長い思考予算は必要ない。
- スキーマは推論の補助手段ではなく、**契約**として扱う。ここでの主な役割は、後続処理との相互運用性である。
- ランタイムがサポートしている場合は、デバッグ目的のみで内部推論のトレースをログに記録し、監査証跡の一部としては決して含めないこと。

### Qwen3固有の事項

`node-llama-cpp` において、Qwenの思考挙動をクリーンに切り替えるには、ラッパーオプションを利用する：

```typescript
import { QwenChatWrapper } from "node-llama-cpp";

const reasoningWrapper = new QwenChatWrapper({
    thoughts: "auto",
    keepOnlyLastThought: true
});

const nonReasoningWrapper = new QwenChatWrapper({
    thoughts: "discourage"
});
```

次に、そのフェーズ/実行で使用したいラッパーを用いてチャットセッションを作成する：

```typescript
const session = new LlamaChatSession({
    contextSequence: context.getSequence(),
    systemPrompt,
    chatWrapper: reasoningWrapper // or nonReasoningWrapper
});
```

有用なパターンとして、フェーズごとにラッパーモードを使い分ける方法がある：

- フェーズ1（Facts）およびフェーズ4（Policy Check）では `thoughts: "discourage"` ―― 機械的な作業。
- フェーズ2（Red Flags）、フェーズ3（Legitimacy）、およびフェーズ5（Decision）では `thoughts: "auto"` ―― 判断を伴う作業。

これにより、重要な場面での推論を維持しつつ、全体のレイテンシを低く抑えることができる。

### フェーズごとの呼び出し

- **フェーズ1（Facts）** - 非推論モデルは、入力に存在しないにもかかわらず、もっともらしく見える事実項目をハルシネーションする傾向がある。スキーマを厳格化し（`minItems`、列挙型のようなフィールド）、「推論しないこと」と明示的に指示する。
- **フェーズ2（Red Flags）** - 推論モデルは、不正のフレーミングが与えられると過剰に疑念を抱きやすい。オープンエンドなレッドフラッグ生成ではなく、固定のチェックポイントリストをアンカーとする。
- **フェーズ3（Legitimacy）** - このフェーズは、まさにフェーズ2のバイアスに対抗するために存在する。モデルのクラスに関わらず、トークン節約のためにフェーズ2に統合してはならない。これは構造的な対抗手段である。
- **フェーズ4（Policy Check）** - どちらのクラスにおいても、ポリシーを文章で記述するよりも、インラインJSONとして注入する方が効果的である。これにより、ドリフトや暗黙的なルールの創出を抑制できる。
- **フェーズ5（Decision）** - 信頼度のキャリブレーションはクラス間で大きく異なる。推論モデルによる `confidence: 0.79` は、ベースモデルの `0.79` と直接比較できるものではない。信頼度はモデル内部のものとして扱い、代わりに `final_decision` と `policy_outcome` に基づいてルーティングする。

---

## 推奨されるコード読解順

1. `promptJson`
2. `extractFacts`
3. `screenRedFlags`
4. `assessLegitimacy`
5. `checkPolicy`
6. `makeDecision`
7. `runChainOfThoughtReturnDecision`

この順序は実行時の流れを反映しており、例の論理展開を追いやすくしている。
