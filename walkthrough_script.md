# StarrDrishti — 20-Minute AI Code Walkthrough Script

Use this as a presenter-ready guide during your walkthrough. Every section is time-boxed, names the exact file to open on screen, and gives you word-for-word talking points anchored in the actual code.

> **Core narrative to repeat throughout:**
> *AI does **perception and explanation**; deterministic C# and PostgreSQL do **money, fraud, routing, and state**.*

---

## Pacing Overview (20 min total)

| Time | Section | Files to Open |
|---|---|---|
| `0:00 – 2:00` | 1. Problem & Architecture Overview | [ARCHITECTURE.md](file:///c:/Users/shreyas/Desktop/Projects/starr-drishti/ARCHITECTURE.md), [001_schema.sql](file:///c:/Users/shreyas/Desktop/Projects/starr-drishti/db/001_schema.sql) |
| `2:00 – 5:30` | 2. Durable Ingestion Pipeline & Validation | [ClaimIngestionWorker.cs](file:///c:/Users/shreyas/Desktop/Projects/starr-drishti/src/StarrDrishti.Infrastructure/Workers/ClaimIngestionWorker.cs), [DocumentValidator.cs](file:///c:/Users/shreyas/Desktop/Projects/starr-drishti/src/StarrDrishti.Domain/Validation/DocumentValidator.cs) |
| `5:30 – 9:00` | 3. AI Perception Boundary & Caching | [IDocumentIntelligenceProvider.cs](file:///c:/Users/shreyas/Desktop/Projects/starr-drishti/src/StarrDrishti.Application/Interfaces/IDocumentIntelligenceProvider.cs), [GeminiDocumentIntelligenceProvider.cs](file:///c:/Users/shreyas/Desktop/Projects/starr-drishti/src/StarrDrishti.Infrastructure/Ai/GeminiDocumentIntelligenceProvider.cs) |
| `9:00 – 12:30` | 4. Deterministic Adjudication & Fraud (Zero LLM) | [DeterministicAdjudicationEngine.cs](file:///c:/Users/shreyas/Desktop/Projects/starr-drishti/src/StarrDrishti.Domain/Adjudication/DeterministicAdjudicationEngine.cs), [FraudDetectionService.cs](file:///c:/Users/shreyas/Desktop/Projects/starr-drishti/src/StarrDrishti.Domain/Fraud/FraudDetectionService.cs), [starr-rules-v1.json](file:///c:/Users/shreyas/Desktop/Projects/starr-drishti/rules/starr-rules-v1.json) / [v2](file:///c:/Users/shreyas/Desktop/Projects/starr-drishti/rules/starr-rules-v2.json) |
| `12:30 – 14:30` | 5. Grounded Single-Claim Officer Copilot | [ClaimChatGrounding.cs](file:///c:/Users/shreyas/Desktop/Projects/starr-drishti/src/StarrDrishti.Domain/Copilot/ClaimChatGrounding.cs), [ClaimChatService.cs](file:///c:/Users/shreyas/Desktop/Projects/starr-drishti/src/StarrDrishti.Infrastructure/Ai/ClaimChatService.cs) |
| `14:30 – 16:30` | 6. Legacy SOAP 1.1 Integration & Outbox | [StarrSoapClient.cs](file:///c:/Users/shreyas/Desktop/Projects/starr-drishti/src/StarrDrishti.Infrastructure/Soap/StarrSoapClient.cs), [SoapOutboxWorker.cs](file:///c:/Users/shreyas/Desktop/Projects/starr-drishti/src/StarrDrishti.Infrastructure/Workers/SoapOutboxWorker.cs) |
| `16:30 – 18:00` | 7. Evals, M7 Evolution & Tests | [EvalRunnerService.cs](file:///c:/Users/shreyas/Desktop/Projects/starr-drishti/src/StarrDrishti.Infrastructure/Evals/EvalRunnerService.cs), [EvalMetricsCalculator.cs](file:///c:/Users/shreyas/Desktop/Projects/starr-drishti/src/StarrDrishti.Domain/Evals/EvalMetricsCalculator.cs) |
| `18:00 – 20:00` | 8. Close, UI Recap & Q&A Buffer | [App.jsx](file:///c:/Users/shreyas/Desktop/Projects/starr-drishti/frontend/src/App.jsx), [Program.cs](file:///c:/Users/shreyas/Desktop/Projects/starr-drishti/src/StarrDrishti.Api/Program.cs) |

---

## 1. Opening & Architecture (`0:00 – 2:00`)

**Open:** [ARCHITECTURE.md](file:///c:/Users/shreyas/Desktop/Projects/starr-drishti/ARCHITECTURE.md#L1-L25) and briefly scroll [001_schema.sql](file:///c:/Users/shreyas/Desktop/Projects/starr-drishti/db/001_schema.sql)

**Say:**
> "StarrDrishti is an AI claims adjudication copilot for Starr Health built on **.NET 11**, **PostgreSQL 16**, and **React 19**.
>
> The single most important architectural decision is the **strict LLM boundary**:
> - **Clean Architecture layering:**
>   - `StarrDrishti.Domain` has **zero external dependencies** — it holds the deterministic adjudication engine, 4-signal fraud detection, document validator, copilot grounding/PII masking, and eval metrics math.
>   - `StarrDrishti.Application` defines the swappable seams: `IDocumentIntelligenceProvider` and `ISoapCoreClient`.
>   - `StarrDrishti.Infrastructure` holds raw Npgsql SQL persistence, Gemini integration, SOAP 1.1 client, and two background workers.
>   - `StarrDrishti.Api` serves Minimal APIs with HS256 JWT auth (`officer`/`supervisor`/`admin`) and the built React SPA.
> - **Same binary, decoupled runtime (`RUN_MODE`):** In [Program.cs](file:///c:/Users/shreyas/Desktop/Projects/starr-drishti/src/StarrDrishti.Api/Program.cs#L65-L85), `RUN_MODE=api` serves HTTP only, while `RUN_MODE=worker` registers `ClaimIngestionWorker` and `SoapOutboxWorker` with a 45-second shutdown timeout.
> - **PostgreSQL is the durable queue and audit store:** No Redis or RabbitMQ needed for this workload. `claims` doubles as the lease-based job queue, `soap_sync_records` is our transactional outbox, `llm_cache` caches extractions by content hash, and `audit_events` is append-only."

**Quick visual check in [001_schema.sql](file:///c:/Users/shreyas/Desktop/Projects/starr-drishti/db/001_schema.sql):**
- Point out `claims` partial index `idx_claims_queue_poll`, `claim_line_items` with `rule_trace_json`, `fraud_fingerprints`, `soap_sync_records`, `llm_cache`, and `eval_runs`.

---

## 2. Durable Ingestion Pipeline & Validation (`2:00 – 5:30`)

**Open:** [ClaimIngestionWorker.cs](file:///c:/Users/shreyas/Desktop/Projects/starr-drishti/src/StarrDrishti.Infrastructure/Workers/ClaimIngestionWorker.cs) and [DocumentValidator.cs](file:///c:/Users/shreyas/Desktop/Projects/starr-drishti/src/StarrDrishti.Domain/Validation/DocumentValidator.cs)

**Scroll to:**
1. `TryAcquireNextLeaseAsync` ([ClaimIngestionWorker.cs](file:///c:/Users/shreyas/Desktop/Projects/starr-drishti/src/StarrDrishti.Infrastructure/Workers/ClaimIngestionWorker.cs#L141-L176))
   > "Workers poll Postgres using `FOR UPDATE SKIP LOCKED`, which lets multiple worker replicas run concurrently without double-claiming rows. It also reclaims expired leases (`locked_until < now()`) and issues a fresh `lease_token` UUID — every stage update checks `WHERE id = $1 AND lease_token = $2` so a stale worker can never overwrite a newer owner."
2. Graceful drain ([ClaimIngestionWorker.cs](file:///c:/Users/shreyas/Desktop/Projects/starr-drishti/src/StarrDrishti.Infrastructure/Workers/ClaimIngestionWorker.cs#L91-L115))
   > "Notice `stoppingToken` is checked *only* before leasing the next row. Once a claim is leased, it runs under an isolated 40-second `graceCts`. On `SIGTERM`, in-flight claims finish cleanly; if the 40s window expires, `ReleaseLeaseWithoutPenaltyAsync` requeues the claim without incrementing `attempt_count`. Rate limits (`GeminiRateLimitException`) also requeue without burning retry budget."
3. Pipeline stages in `ProcessClaimAsync` ([ClaimIngestionWorker.cs](file:///c:/Users/shreyas/Desktop/Projects/starr-drishti/src/StarrDrishti.Infrastructure/Workers/ClaimIngestionWorker.cs#L178-L260))
   - `downloading` → pre-flight `DocumentValidator.ValidateFile` → `fetching_policy` (SOAP `GetPolicy`) → `extracting` (Gemini) → `fraud_check` (**runs before adjudication**) → `adjudicating` (deterministic engine + outbox enqueue) → `done`.
   - Call out `stage_timings_ms`: every stage records exact elapsed ms into JSONB.
4. Pre-flight validation in [DocumentValidator.cs](file:///c:/Users/shreyas/Desktop/Projects/starr-drishti/src/StarrDrishti.Domain/Validation/DocumentValidator.cs#L61-L86)
   > "Before we spend a single token on Gemini, `DocumentValidator` checks extension allowlist, magic-byte signatures (`%PDF-`, JPEG `FF D8 FF`, PNG 8-byte header), extension-to-MIME consistency, and structural integrity (`%%EOF` + `obj` for PDFs, `SOS`/`EOI` framing for JPEGs, `IHDR`/`IDAT`/`IEND` chunks for PNGs). Corrupted files fail permanently (`InvalidDocumentException`) without retries or wasted API calls."

---

## 3. AI Perception Boundary & Caching (`5:30 – 9:00`)

**Open:** [IDocumentIntelligenceProvider.cs](file:///c:/Users/shreyas/Desktop/Projects/starr-drishti/src/StarrDrishti.Application/Interfaces/IDocumentIntelligenceProvider.cs) → [GeminiDocumentIntelligenceProvider.cs](file:///c:/Users/shreyas/Desktop/Projects/starr-drishti/src/StarrDrishti.Infrastructure/Ai/GeminiDocumentIntelligenceProvider.cs)

**Scroll to:**
1. Seam interface ([IDocumentIntelligenceProvider.cs](file:///c:/Users/shreyas/Desktop/Projects/starr-drishti/src/StarrDrishti.Application/Interfaces/IDocumentIntelligenceProvider.cs#L82-L93))
   > "All AI calls sit behind `IDocumentIntelligenceProvider` with two methods: `ExtractClaimAsync` and `ChatWithClaimAsync`. In production for India data residency, we can swap Gemini Developer API for Vertex AI (Mumbai) or an on-prem VLM via DI without touching adjudication, fraud, or UI code."
2. Structured extraction prompt ([GeminiDocumentIntelligenceProvider.cs](file:///c:/Users/shreyas/Desktop/Projects/starr-drishti/src/StarrDrishti.Infrastructure/Ai/GeminiDocumentIntelligenceProvider.cs#L37-L68))
   > "We send the entire claim packet in **one labeled multimodal call** (`=== DOCUMENT: filename ===`). The prompt enforces:
   > - Per-document metadata inside `documents[]` (crucial for per-document date/total fraud checks).
   > - Bilingual handling: `raw_script_text` preserves original Devanagari/handwritten text only when non-English/handwritten; `english_text` gives a concise English summary.
   > - Flat root `line_items[]` with exact provenance (`document_filename`, `source_page`, `charge_category`, `billed_amount`, `bill_key`, `confidence`).
   > - `temperature = 0.0`, `responseMimeType = "application/json"`, `mediaResolution = "MEDIA_RESOLUTION_MEDIUM"`, and `thinkingLevel = "MINIMAL"` for low-latency deterministic JSON."
3. Caching, chunking, rate limiting & fallback:
   - **SHA-256 `llm_cache`** ([lines 95-102](file:///c:/Users/shreyas/Desktop/Projects/starr-drishti/src/StarrDrishti.Infrastructure/Ai/GeminiDocumentIntelligenceProvider.cs#L95-L102), [lines 449-461](file:///c:/Users/shreyas/Desktop/Projects/starr-drishti/src/StarrDrishti.Infrastructure/Ai/GeminiDocumentIntelligenceProvider.cs#L449-L461)): key is `SHA256(sorted file SHA-256s | model | prompt_version)`. Cache hits skip the API and zero out billed tokens on the claim.
   - **15 MB chunking** ([lines 109-123](file:///c:/Users/shreyas/Desktop/Projects/starr-drishti/src/StarrDrishti.Infrastructure/Ai/GeminiDocumentIntelligenceProvider.cs#L109-L123)): payloads over 15 MB split evenly into 2 chunks via greedy bin-packing (`SplitIntoTwoChunks`) and merge cleanly.
   - **Primary → Fallback model** (`gemini-3.5-flash-lite` → `gemini-3.1-flash-lite`) on 429/5xx, plus `ParseRetryAfter` so the worker backs off for the exact server-requested delay.
   - **In-process `TokenBucketRateLimiter`** ([lines 581-612](file:///c:/Users/shreyas/Desktop/Projects/starr-drishti/src/StarrDrishti.Infrastructure/Ai/GeminiDocumentIntelligenceProvider.cs#L581-L612)): caps RPM to stay under provider quota.

*(Good place to note a known engineering detail if asked: `GeminiOptions.RpmLimit` clamps to `Math.Min(10, rpm)` inside the options class while `Program.cs` passes up to `15`, and `TokenBucketRateLimiter` enforces `Math.Clamp(rpmLimit, 1, 10)` — so effective per-process rate is conservatively capped at 10 RPM.)*

---

## 4. Deterministic Adjudication & Fraud (`9:00 – 12:30`)

**Open:** [DeterministicAdjudicationEngine.cs](file:///c:/Users/shreyas/Desktop/Projects/starr-drishti/src/StarrDrishti.Domain/Adjudication/DeterministicAdjudicationEngine.cs), [FraudDetectionService.cs](file:///c:/Users/shreyas/Desktop/Projects/starr-drishti/src/StarrDrishti.Domain/Fraud/FraudDetectionService.cs), and [starr-rules-v2.json](file:///c:/Users/shreyas/Desktop/Projects/starr-drishti/rules/starr-rules-v2.json)

**Say:**
> "Once extraction finishes, **the LLM is completely done with money and decisions**. Everything from here is pure C# `decimal` arithmetic with `AwayFromZero` rounding."

**Walk through the exact calculation order in [DeterministicAdjudicationEngine.cs](file:///c:/Users/shreyas/Desktop/Projects/starr-drishti/src/StarrDrishti.Domain/Adjudication/DeterministicAdjudicationEngine.cs):**
1. **Rule routing by admission date** ([RulesetConfig.cs](file:///c:/Users/shreyas/Desktop/Projects/starr-drishti/src/StarrDrishti.Domain/Adjudication/RulesetConfig.cs#L121-L143)):
   - `admission_date < 2027-01-01` (or missing) → `v1` (`rules/starr-rules-v1.json`).
   - `admission_date >= 2027-01-01` → `v2` (`rules/starr-rules-v2.json`: M7 day-care waiver + 15% non-network co-pay capped at 30% total).
2. **Intra-claim deduplication** (`seenBillLines`) — prevents double-counting repeated bill lines within the same claim packet.
3. **Waiting periods (Clauses 3.1 / 3.2)** — 30-day initial illness waiting period (accidents exempt) and 24-month specific conditions (cataract, hernia, knee replacement, etc.).
4. **Exact deduction waterfall:**
   - **(a) Clause 5.1 non-payables** (admission kit, toiletries, gloves, attendant, diet, cosmetic) → 0.
   - **(b) Clauses 4.1 & 4.2 room/ICU rent cap + proportionate deduction** — skipped under M7 `v2` for `daycare` claims (`ResolveClaimType` checks same-day admit/discharge or `\bday[\s-]?care\b` regex). Rounds per line item so claim header reconciles exactly with `SUM(claim_line_items.payable_amount)`.
   - **(c) Clause 4.3 cataract sub-limit** (SMART ₹40k, FAMILY ₹35k, SENIOR ₹30k) applied *after* non-payables & proportionate deduction.
   - **(d) Clause 6.1 declarative `coPayRules[]` + M7 non-network co-pay** — e.g. Senior 20% base + Smart age ≥ 61 10%, plus v2 non-network 15%, **clamped to `max_total_copay_pct` (30%)**.
5. **Sum insured cap** & **per-line `rule_trace_json`** with exact policy citations (`ResolvePolicyCitation`).
6. **Decision precedence:** `query > reject > approve > partial`. Any fraud flag *or* unknown network status under M7 forces `query` for human review — never auto-reject.

**Switch to [FraudDetectionService.cs](file:///c:/Users/shreyas/Desktop/Projects/starr-drishti/src/StarrDrishti.Domain/Fraud/FraudDetectionService.cs) (45 seconds):**
- **4 independent signals** (all citing Clause 7.4):
  1. `impossible_dates` — checked **per document first**, then merged claim dates (catches a forged bill even if merged dates look fine).
  2. `total_mismatch` — deduplicates repeated bill numbers, compares per-document line-item sum vs. `printed_bill_total` (tolerance ₹10).
  3. `name_age_mismatch` — normalizes honorifics (`Mr.`, `Mrs.`, `Dr.`, `Shri`, `Smt.`) and compares extracted docs vs. SOAP `GetPolicy` snapshot (age tolerance ±2 years).
  4. `duplicate_bill` — cross-claim lookup via `fraud_fingerprints` table on normalized `bill_number` and `file_sha256` ([AdjudicationPipelineServices.cs](file:///c:/Users/shreyas/Desktop/Projects/starr-drishti/src/StarrDrishti.Infrastructure/Adjudication/AdjudicationPipelineServices.cs#L150-L185)).

---

## 5. Grounded Single-Claim Officer Copilot (`12:30 – 14:30`)

**Open:** [ClaimChatGrounding.cs](file:///c:/Users/shreyas/Desktop/Projects/starr-drishti/src/StarrDrishti.Domain/Copilot/ClaimChatGrounding.cs) → [ClaimChatService.cs](file:///c:/Users/shreyas/Desktop/Projects/starr-drishti/src/StarrDrishti.Infrastructure/Ai/ClaimChatService.cs)

**Say:**
> "Officers can ask follow-up questions about a claim in the Workbench — *'Why was ₹12,400 deducted?'* or *'Is this hospital network?'*. This is strictly **read-only, single-claim grounded RAG** without a vector DB."

**Highlight 4 guardrails:**
1. **Strict scoping:** `ClaimChatService` loads *only* the active `submission_version`'s documents, pages, line-item `rule_trace_json`, and fraud evidence for that single `claimId`.
2. **Version-aware policy catalog:** `PolicyClauseCatalog.GetClausesForClaim` strips out M7 `v2` clauses (and `V2Note` text) when explaining a `v1` claim, preventing policy bleed.
3. **PII masking & payload hygiene:** `StripRawXmlFromPolicySnapshot` drops raw SOAP XML; `MaskSensitiveIdentifiers` redacts Aadhaar and PAN patterns with `[GeneratedRegex]` before the prompt leaves the server.
4. **Structured citations & audit:** Forces JSON output (`answer`, `document_citations`, `policy_citations`), caps chat history to 6 turns / 1,000 chars, logs token usage and `officer_chat_queried` to `audit_events`.

---

## 6. Legacy SOAP 1.1 Integration & Outbox (`14:30 – 16:30`)

**Open:** [StarrSoapClient.cs](file:///c:/Users/shreyas/Desktop/Projects/starr-drishti/src/StarrDrishti.Infrastructure/Soap/StarrSoapClient.cs) and [SoapOutboxWorker.cs](file:///c:/Users/shreyas/Desktop/Projects/starr-drishti/src/StarrDrishti.Infrastructure/Workers/SoapOutboxWorker.cs)

**Say:**
> "Legacy SOAP 1.1 core systems are notoriously flaky, so we isolate them behind two layers of resilience:
> 1. **`SoapResilienceHandler`** ([StarrSoapClient.cs](file:///c:/Users/shreyas/Desktop/Projects/starr-drishti/src/StarrDrishti.Infrastructure/Soap/StarrSoapClient.cs#L12-L90)): `DelegatingHandler` with buffered request cloning, 30s per-attempt timeout, up to 2 retries on 5xx/timeout/network errors with jittered exponential backoff.
> 2. **Session token caching** (`GetOrRefreshSessionTokenAsync`): thread-safe `SemaphoreSlim` refreshes the SOAP session token proactively every 5 minutes or 25 calls, and reactively retries once on `SoapSessionExpiredException`.
> 3. **Transactional Outbox (`SoapOutboxWorker`):** When `PostgresAdjudicationEngine` commits a decision, it inserts into `soap_sync_records` in the **same DB transaction** with idempotency key `{claim_id}:v{decision_version}`. The worker polls with `FOR UPDATE SKIP LOCKED`, sends `SubmitClaimDecision`, uses a 40s graceful drain token on shutdown, and retries failures with exponential backoff up to 1 hour. Everything logs `soap_synced` / `soap_failed` into `audit_events`."

---

## 7. Eval Harness, M7 Evolution & Tests (`16:30 – 18:00`)

**Open:** [EvalMetricsCalculator.cs](file:///c:/Users/shreyas/Desktop/Projects/starr-drishti/src/StarrDrishti.Domain/Evals/EvalMetricsCalculator.cs) and [EvalRunnerService.cs](file:///c:/Users/shreyas/Desktop/Projects/starr-drishti/src/StarrDrishti.Infrastructure/Evals/EvalRunnerService.cs#L118-L210)

**Say:**
> "We treat adjudication quality like a tested software pipeline:
> - **Shadow evals (`persist=false`):** `EvalRunnerService` runs `gold_set_20` or `m7_eval_set` directly against persisted extractions and policy snapshots without touching `claims` or the SOAP outbox. We can force `v1` (Before) vs. `auto` date-routed `v1`+`v2` (After) and record reproducible snapshots in `eval_runs` with `dataset_hash`.
> - **True math in [EvalMetricsCalculator.cs](file:///c:/Users/shreyas/Desktop/Projects/starr-drishti/src/StarrDrishti.Domain/Evals/EvalMetricsCalculator.cs):**
>   - Micro-averaged `F1 = 2·TP / (2·TP + FP + FN)`.
>   - `PayableMAE` computed strictly over found claims.
>   - `OverrideRatePct` computed over *reviewed* claims (not all ready claims).
>   - `TotalStageLatencyMs` sums actual pipeline stage times without queue wait noise.
> - **44 unit tests** in `StarrDrishti.Domain.Tests` (`xunit.v3` / MTP):
>   - `AdjudicationEngineTests` (16), `DocumentValidatorTests` (16), `EvalMetricsCalculatorTests` (8), `ClaimChatGroundingTests` (4).
> - **M7 zero-breakage DB migration:** [002_m7_policy_evolution.sql](file:///c:/Users/shreyas/Desktop/Projects/starr-drishti/db/002_m7_policy_evolution.sql) sets `SET lock_timeout = '3s';` and makes strictly additive changes (`effective_from`, nullable `network_hospital`, `decision_reason`, `claim_type`)."

---

## 8. Closing, UI & Q&A Buffer (`18:00 – 20:00`)

**Open:** [App.jsx](file:///c:/Users/shreyas/Desktop/Projects/starr-drishti/frontend/src/App.jsx) (show function structure: `LoginScreen`, `UploadClaimModal`, `EvalsView`, `ClaimDetailView`)

**Say:**
> "On the frontend, the React 19 Workbench surfaces the queue with fraud flags, a sticky split-screen `ClaimDetailView` with the PDF/image viewer alongside line-item rule traces, Hindi/English OCR toggle, network confirmation, manual override workflow (mandatory reason), grounded Officer Copilot chat, and an `EvalsView` tracking runs, cost-in-INR, and turnaround metrics.
>
> To wrap up: the AI never decides a rupee — it extracts structured evidence with page citations and explains deterministic outcomes. Every calculation, fraud signal, outbox write, and audit entry is reproducible, testable, and safe to evolve across policy versions."

---

## Likely Q&A Cheat Sheet

| Question | Crisp Answer |
|---|---|
| **Why not let the LLM calculate the payable amount?** | LLMs hallucinate arithmetic, rounding, and clause ordering. Putting `DeterministicAdjudicationEngine` in zero-dependency C# gives exact `decimal` math, unit testability, versioned `rule_trace_json`, and zero-breakage `v1`/`v2` policy evolution. |
| **What happens if Gemini returns 429 or goes down?** | `GeminiDocumentIntelligenceProvider` falls back from `gemini-3.5-flash-lite` to `gemini-3.1-flash-lite`. If both return 429, it throws `GeminiRateLimitException` with the parsed `retryDelay`, and `ClaimIngestionWorker` requeues *without* incrementing `attempt_count`. |
| **What if a worker container restarts mid-claim?** | `ProcessClaimAsync` and `SoapOutboxWorker` run in-flight work under an isolated 40s grace `CancellationTokenSource` (with `HostOptions.ShutdownTimeout = 45s`). If time runs out, the claim lease is released cleanly without penalty. |
| **How do you handle data residency / DPDP in production?** | Postgres and files stay on-prem/India-region; `ClaimChatGrounding` already masks Aadhaar/PAN and strips raw SOAP XML. For real PHI multimodal OCR, `IDocumentIntelligenceProvider` lets us swap Gemini Developer API for Vertex AI (India region) or an on-prem VLM, and `PII_VAULT_ENABLED` is earmarked for pre-inference tokenization. |
| **How do you prevent duplicate claims or double payouts?** | Three layers: (1) intra-claim line deduplication (`seenBillLines`), (2) cross-claim `fraud_fingerprints` on normalized `bill_number` + `file_sha256` routing to `query`, and (3) SOAP outbox idempotency key `{claim_id}:v{decision_version}`. |
