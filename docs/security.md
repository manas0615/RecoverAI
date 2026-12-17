# Security & Trust Boundaries

RecoverAI is engineered around a zero-trust boundary between untrusted AI reasoning and deterministic financial execution. Because it is a prototype, this document specifies both implemented controls and their actual boundaries.

---

## 1. Webhook Cryptographic Ingestion
- **Endpoint:** `POST /webhooks/razorpay/{merchant_id}`
- **Implementation:** `WebhookVerifier` (`recoverai/ingestion/razorpay/signature.py`) computes HMAC-SHA256 over the raw request body using `RAZORPAY_WEBHOOK_SECRET` and compares against `X-Razorpay-Signature` with `hmac.compare_digest`.
- **Failure Behavior:** Missing or invalid signatures raise `InvalidWebhookSignature` (`EventIngestionError`), returning `HTTP 400`.

## 2. Idempotency & Replay Protection
- **Webhook Deduplication:** `revenue_events` enforces `CREATE UNIQUE INDEX idx_revenue_events_source ON revenue_events(source_type, source_event_id) WHERE source_event_id IS NOT NULL`. Replayed webhooks raise `DuplicateEntityError` → `DuplicateWebhookEvent` and are acknowledged with `{"status": "duplicate"}`.
- **Action Uniqueness:** `recovery_actions` enforces unique indexes on `idempotency_key` (SHA-256 of `action_id`) and `(case_id, action_type, attempt_number)`.

## 3. Financial Execution Barrier
- **Deterministic Policy:** `PolicyEngine.evaluate()` validates every `InterventionPlan` before execution and is re-evaluated inside `RecoveryActionService.execute_action()`.
- **High-Value Escalation:** `HIGH_VALUE_THRESHOLD_INR` (default `40000_00` minor units / ₹40,000) routes mutating actions to `ESCALATE` (`HIGH_VALUE_ACTION`).
- **Attempt Bounds:** `max_attempts_per_case=3` suppresses further mutating actions (`SUPPRESS`: `ATTEMPT_LIMIT_REACHED`).
- **Atomic Execution Claim:** `RecoveryActionRepository.claim_for_execution()` executes a conditional SQLite `UPDATE` (`WHERE action_id = ? AND status IN ('PROPOSED', 'ESCALATED')`) and checks `cur.rowcount == 1` to prevent concurrent double-execution.

## 4. Verification Integrity
- **Exact Evidence Matching:** `VerificationEngine._verify_payment_link()` requires a `PAYMENT_LINK_PAID` event with non-null `amount` and exact `currency` and `amount_minor` match against `case.amount_at_risk`.
- **Fail-Closed Behavior:** Missing `amount`, currency mismatch, or amount mismatch produces `VerifiedState.UNKNOWN`, leaving the action in `VERIFICATION_PENDING` or `EXECUTION_UNKNOWN`.

## 5. API Authentication & Rate Limiting
- **Key Separation (`recoverai/api/security.py`):**
  - `require_frontend_key`: Validates `X-API-Key` against `FRONTEND_API_KEY` or `N8N_API_KEY`.
  - `require_n8n_key` (on `POST /mcp/execute`): Strictly requires `N8N_API_KEY` (`HTTP 403` if `FRONTEND_API_KEY` is supplied).
- **Rate Limiting (`RateLimiter` in `recoverai/api/main.py`):** Protects `/mcp/execute`, `/recovery-cases/{case_id}/analyze`, `/approve`, and `/abort` with an in-memory per-IP window (`RATE_LIMIT_CALLS=5` per `60` seconds).

## 6. Test Mode Isolation & Secret Handling
- **Razorpay Test Mode:** `RazorpayAdapter.execute_payment_link()` returns `FAILED_BEFORE_SEND` if `config.mode != "test"`. During `ENVIRONMENT=test`, live HTTP requests are blocked unless `ALLOW_REAL_RAZORPAY=1` is set.
- **Secrets:** `RAZORPAY_KEY_SECRET`, `RAZORPAY_WEBHOOK_SECRET`, `GEMINI_API_KEY`, `GROQ_API_KEY`, `HF_TOKEN`, and `N8N_API_KEY` remain server-side in `.env`.
- **Prototype Boundary:** `VITE_API_KEY` (`test_frontend_key_default`) is bundled into the frontend client and is observable in the browser; it is a lightweight prototype credential, not a production auth system. Similarly, the in-memory `RateLimiter` does not persist across restarts or parse `X-Forwarded-For`.
