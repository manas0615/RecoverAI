# Failure Handling & Resilience

RecoverAI is designed to fail closed on ambiguous financial state and degrade gracefully when external AI or orchestration services are unavailable.

---

## 1. Razorpay Provider Failures

### Request Timeouts & Network Errors
When `RazorpayAdapter.execute_payment_link()` encounters `TimeoutError` or `urllib.error.URLError`:
- **Result:** Returns `RazorpayExecutionResultType.TIMEOUT_UNKNOWN` or `NETWORK_UNKNOWN`.
- **State Transition:** `RazorpayExecutionService` transitions the `RecoveryAction` to `ActionStatus.EXECUTION_UNKNOWN` and `RecoveryActionService` logs `ACTION_EXECUTION_UNKNOWN`.
- **Quarantine:** `PolicyEngine` (Rule 1.2: `UNCERTAIN_EXTERNAL_STATE`) denies any new action of the same `action_type` while an `EXECUTION_UNKNOWN` action exists. `RecoveryStateMachine` also blocks blind `UNKNOWN -> EXECUTING` transitions (`UnknownStateError`).
- **Reconciliation:** `VerificationEngine._verify_payment_link()` can still reconcile an `EXECUTION_UNKNOWN` action if a `PAYMENT_LINK_PAID` event later arrives whose `reference_id` matches `action.idempotency_key`.

### Provider Rejection (`HTTPError`)
If Razorpay returns an HTTP error (e.g., 4xx/5xx):
- `RazorpayAdapter` returns `PROVIDER_REJECTED` with `HTTP <code>`.
- `RazorpayExecutionService` sets `action.failure_reason` and moves the action to `VERIFICATION_PENDING`.
- `VerificationEngine._verify_payment_link()` detects `external_reference is None and failure_reason is not None` and records `VerifiedState.FAILURE` (`VerificationSource.RAZORPAY_API`), moving the case back to `PLANNING`.

### Failed-Before-Send
If `mode != "test"`, `PolicyDecision` is missing/not `APPROVE`, or `action_type != CREATE_PAYMENT_LINK`, `RazorpayAdapter` returns `FAILED_BEFORE_SEND` without making an HTTP request, and `RazorpayExecutionService` moves the action to `ESCALATED`.

---

## 2. Webhook Ingestion & Ordering

- **Signature / Payload Errors:** Missing `X-Razorpay-Signature`, invalid HMAC, malformed JSON, or unsupported event types return `HTTP 400`.
- **Duplicate Webhooks:** `DuplicateWebhookEvent` is caught and returns `HTTP 200` (`{"status": "duplicate"}`).
- **Post-Ingestion Processing Errors:** In `recoverai/api/main.py` (`razorpay_webhook`), exceptions during case creation, background analysis scheduling, or `reconcile_case()` are caught, logged, and still return `HTTP 200` (`{"status": "processed"}`) so Razorpay does not endlessly retry; startup reconciliation (`lifespan`) processes unprocessed `PAYMENT_FAILED` events and pending verifications on restart.
- **Out-of-Order `payment_link.paid`:** If `payment_link.paid` arrives before an action's `external_reference` is persisted, `get_by_external_reference` returns `[]` and the webhook returns `{"status": "processed"}`. Startup reconciliation (`lifespan`) later calls `VerificationEngine.reconcile_case()` for all pending actions.

---

## 3. LLM Gateway & Intelligence Failures

- **Multi-Provider Fallback:** `ConcreteLLMGateway` tries configured providers in order (default: `GeminiAdapter` → `GroqAdapter` → `HuggingFaceAdapter`).
- **Exception Handling:** `ConfigurationError`, `ProviderError` (including HTTP `429` or `500`), `json.JSONDecodeError`, and Pydantic `ValidationError` are caught per provider.
- **Deterministic Fallback:** If all providers fail, `ConcreteLLMGateway` raises `GatewayError`, which `RevenueIntelligenceAnalyzer.analyze()` catches and replaces with `_deterministic_cause_assessment()` and `_deterministic_intervention_plan()` (`selection_model_version="deterministic_1.0"`).

---

## 4. Database & Orchestration Failures

- **SQLite Transactions:** `TransactionManager.transaction()` wraps mutations in `BEGIN ... COMMIT` with automatic `ROLLBACK` on exception, using WAL mode for file-backed SQLite.
- **n8n Unavailability:** If `N8N_BASE_URL` is unset or the HTTP POST to n8n fails/times out (5s timeout), `RecoveryActionService._trigger_n8n()` returns `False` and records `AuditEventType.WORKFLOW_TRIGGER_FAILED` without rolling back the committed recovery action.
