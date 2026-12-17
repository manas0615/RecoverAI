# API Reference

All routes are defined in `recoverai/api/main.py`.

> [!NOTE]
> When calling through the Vite dev server (`http://localhost:5173`), requests are prefixed with `/api` (e.g., `/api/recovery-cases`), which `frontend/vite.config.ts` rewrites to `http://127.0.0.1:8000/recovery-cases`. Direct backend calls use the paths below without `/api`.

---

## Authentication & Rate Limiting

- **`require_frontend_key`**: Expects `X-API-Key` header matching `FRONTEND_API_KEY` or `N8N_API_KEY`. Returns `401` if missing or invalid.
- **`require_n8n_key`**: Expects `X-API-Key` header matching `N8N_API_KEY`. Returns `401` if missing/invalid, or `403 Insufficient role for this endpoint` if `FRONTEND_API_KEY` is used.
- **`RateLimiter`**: Sliding window per `request.client.host` (`RATE_LIMIT_CALLS=5` per `RATE_LIMIT_PERIOD_SECONDS=60`). Returns `429 Too Many Requests` with `Retry-After`.

---

## Endpoints

### `GET /health`
- **Auth:** None
- **Response (`200 OK`):** `{"status": "ok"}`

### `POST /webhooks/razorpay/{merchant_id}`
Ingests Razorpay webhooks (`payment.failed`, `payment_link.paid`, `payment.authorized`, `payment.captured`, `payment.downtime.started`, `payment.downtime.updated`).
- **Auth:** `X-Razorpay-Signature` header (HMAC-SHA256 over raw body using `RAZORPAY_WEBHOOK_SECRET`). Optional `X-Razorpay-Event-Id` header for deduplication.
- **Responses:**
  - `200 OK`: `{"status": "processed"}` or `{"status": "duplicate"}` (also returns `200` on internal post-ingestion processing errors so Razorpay does not retry; startup/periodic reconciliation picks them up).
  - `400 Bad Request`: Missing `X-Razorpay-Signature` or `EventIngestionError` (invalid signature, malformed JSON, unsupported event).

### `GET /recovery-cases`
- **Auth:** `require_frontend_key`
- **Response (`200 OK`):** `{"cases": [...]}` — Each case includes `case_id`, `merchant_id`, `customer_id`, `status`, `created_at`, `updated_at`, `amount_minor`, `currency`, `verification_count`, `workflow_state`, `outcome_type`, `recovered_amount_minor`, `failure_code`, `recommendation`, `action_type`, `action_status`, `action_id`, `provider`, `external_reference`, `workflow_execution_reference`.

### `GET /recovery-cases/{case_id}`
- **Auth:** `require_frontend_key`
- **Responses:**
  - `200 OK`: Enriched case object with `timeline` (audit events), `events` (source `RevenueEvent`s), `failure_code`, `historical_failure_count`, `recommendation`, `confidence`, `reasoning`, `provenance` (`"Gemini"` or `"Deterministic Fallback"`), `policy_decision`, `policy_reasons`, latest action fields, and latest verification record fields (`verification_state`, `verification_source`, `verification_checked_at`, `observed_event_type`, `observed_amount_minor`, `observed_currency`, `observed_reference`).
  - `400 Bad Request`: Invalid case ID.
  - `404 Not Found`: Case not found.

### `GET /recovery-cases/{case_id}/timeline`
- **Auth:** `require_frontend_key`
- **Response (`200 OK`):** `{"events": [...]}` — List of `AuditEvent.to_dict()` for the case.

### `POST /recovery-cases/{case_id}/analyze`
Runs `RevenueIntelligenceAnalyzer`, evaluates `PolicyEngine`, and executes the action if `APPROVE` or `ESCALATE` (or closes/transitions the case on `DENY`/`SUPPRESS`/`WAIT`).
- **Auth & Limits:** `require_frontend_key`, `RateLimiter`
- **Responses:**
  - `200 OK`:
    ```json
    {
      "status": "success",
      "recommendation": "CREATE_PAYMENT_LINK",
      "recommendation_reason": "...",
      "expected_recovery_value": 10000,
      "recovery_probability": 0.85,
      "probability_meaning": "...",
      "cause_category": "CUSTOMER_SPECIFIC",
      "cause_confidence": 0.7,
      "policy_decision": "APPROVE",
      "policy_reasons": ["POLICY_APPROVED"],
      "model_version": "deterministic_1.0"
    }
    ```
  - `400 Bad Request`: Invalid case ID or `INVALID_STATE: Case is closed`.
  - `404 Not Found`: Case not found.
  - `500 Internal Server Error`: `Analysis unavailable`.

### `POST /recovery-cases/{case_id}/actions/{action_id}/approve`
Approves and resumes an `ESCALATED` action by invoking MCP tool `resume_recovery_action`.
- **Auth & Limits:** `require_frontend_key`, `RateLimiter`
- **Responses:**
  - `200 OK`: `{"status": "success", "result": {...}}`
  - `400 Bad Request`: `INVALID_STATE: Case is closed` or invalid state transition.
  - `500 Internal Server Error`: Unexpected error.

### `POST /recovery-cases/{case_id}/abort`
Aborts the latest action if its status is `PROPOSED`, `AUTHORIZED`, or `ESCALATED`, marking it `CANCELLED` and appending `ACTION_CANCELLED` to `audit_events`.
- **Auth & Limits:** `require_frontend_key`, `RateLimiter`
- **Responses:**
  - `200 OK`: `{"status": "success", "message": "Execution aborted"}`
  - `400 Bad Request`: Cannot abort action in current state.
  - `404 Not Found`: No action found to abort.

### `GET /analytics`
- **Auth:** `require_frontend_key`
- **Response (`200 OK`):** Aggregated metrics: `recovery_rate`, `verification_rate`, `revenue_at_risk`, `verified_recovered`, `performance_7d`, `recovery_outcomes`, `intervention_performance`, `recommendation_source`, `lifecycle`, `failure_causes`, `verification_outcomes`.

### `GET /audit`
- **Auth:** `require_frontend_key`
- **Response (`200 OK`):** `{"events": [...]}` — Up to 1,000 most recent `AuditEvent` records.

### `POST /mcp/execute`
Executes a registered MCP tool by name.
- **Auth & Limits:** `require_n8n_key`, `RateLimiter`
- **Request Body (`MCPExecuteRequest`):** `{"tool": "<tool_name>", "args": {...}}`
- **Responses:**
  - `200 OK`: `{"success": true, "data": ...}` or `{"error": "...", "code": "..."}`
  - `400 Bad Request`: Unknown tool (`UNKNOWN_TOOL`).
