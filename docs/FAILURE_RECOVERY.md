# Failure Recovery Mechanisms

> [!NOTE]
> See [Failure Handling](FAILURE_HANDLING.md) for the complete failure-mode reference.

- **API Timeouts / Network Errors:** `RazorpayAdapter` returns `TIMEOUT_UNKNOWN` or `NETWORK_UNKNOWN`; `RazorpayExecutionService` transitions the action to `EXECUTION_UNKNOWN`. `PolicyEngine` denies new actions of the same type (`UNCERTAIN_EXTERNAL_STATE`) until reconciled.
- **Webhook Errors & Ordering:** Missing/invalid HMAC signatures or malformed JSON return `HTTP 400`. Duplicate `source_event_id` deliveries return `HTTP 200` (`{"status": "duplicate"}`). Post-ingestion processing errors inside `razorpay_webhook` are logged and return `HTTP 200` (`{"status": "processed"}`); startup reconciliation (`lifespan`) reconciles pending actions and unprocessed `PAYMENT_FAILED` events.
- **LLM Gateway Failures:** `ConcreteLLMGateway` falls back across `GeminiAdapter` → `GroqAdapter` → `HuggingFaceAdapter`, and `RevenueIntelligenceAnalyzer` falls back to `deterministic_1.0` on `GatewayError`.
- **Bounded Attempts:** `PolicyEngine` enforces `max_attempts_per_case` (default `3`), returning `SUPPRESS` (`ATTEMPT_LIMIT_REACHED`) once exhausted.
