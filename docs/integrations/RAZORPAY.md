# Razorpay Integration (Test Mode)

RecoverAI integrates with Razorpay strictly in **Test Mode** (`RAZORPAY_MODE=test`).

---

## 1. Configuration
- `RAZORPAY_MODE=test` (required; `RazorpayAdapter` returns `FAILED_BEFORE_SEND` for any other value)
- `RAZORPAY_KEY_ID` & `RAZORPAY_KEY_SECRET` (HTTP Basic Auth for `/v1/payment_links`)
- `RAZORPAY_WEBHOOK_SECRET` (HMAC-SHA256 secret for `WebhookVerifier`)
- `ALLOW_REAL_RAZORPAY=1` (explicit opt-in required when `ENVIRONMENT=test` to allow live HTTP calls)

## 2. Webhook Ingestion (`POST /webhooks/razorpay/{merchant_id}`)
- **Signature Verification:** `WebhookVerifier` (`recoverai/ingestion/razorpay/signature.py`) validates `X-Razorpay-Signature` against raw request bytes using `hmac.compare_digest`. Missing or invalid signatures return `HTTP 400`.
- **Supported Events (`RazorpayNormalizer`):**
  - `payment.failed` → `PAYMENT_FAILED`
  - `payment_link.paid` → `PAYMENT_LINK_PAID`
  - `payment.authorized` → `PAYMENT_AUTHORIZED`
  - `payment.captured` → `PAYMENT_CAPTURED`
  - `payment.downtime.started` / `payment.downtime.updated` → `PAYMENT_DEGRADATION_SIGNAL`
- **Deduplication:** `revenue_events` enforces a unique index on `(source_type, source_event_id)`. Duplicates return `{"status": "duplicate"}`.

## 3. Payment Link Execution (`RazorpayAdapter`)
`RazorpayAdapter.execute_payment_link()` (`recoverai/integrations/razorpay/adapter.py`):
1. Verifies `mode == "test"`, valid `PolicyDecision` (`APPROVE`), matching `case_id`, and `ActionType.CREATE_PAYMENT_LINK`.
2. Truncates `reference_id` to <= 40 characters if needed (preserving a SHA-256 suffix).
3. Sends `POST https://api.razorpay.com/v1/payment_links` with:
   ```json
   {
     "amount": 10000,
     "currency": "INR",
     "reference_id": "act_...",
     "description": "Recovery Action act_..."
   }
   ```
4. Captures `id` (`plink_...`) as `external_reference` and `short_url` as `workflow_execution_reference`.

## 4. Closed-Loop Correlation & Verification
- **Correlation:** If a customer pays the link and fails, Razorpay sends `payment.failed` with `description: "Recovery Action {action_id}"`. `RecoveryCaseManager` parses `{action_id}` and marks that action `VERIFIED_FAILURE` without creating a duplicate case.
- **Verification:** On `payment_link.paid`, `VerificationEngine` matches `external_reference` (or `idempotency_key` for `EXECUTION_UNKNOWN`), asserts non-null `amount` and exact `currency` + `amount_minor` match, and closes the case as `RECOVERED`.
- **Failure Modes:** Timeouts/network errors map to `EXECUTION_UNKNOWN`; HTTP errors map to `PROVIDER_REJECTED` → `VERIFICATION_PENDING` → `VerifiedState.FAILURE`.
