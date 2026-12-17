# Razorpay Integration

> [!NOTE]
> See [Razorpay Integration Guide](integrations/RAZORPAY.md) for full details.

RecoverAI integrates with Razorpay strictly in **Test Mode** (`RAZORPAY_MODE=test`).
- **Webhook Ingestion:** `POST /webhooks/razorpay/{merchant_id}` validates `X-Razorpay-Signature` via `WebhookVerifier` (HMAC-SHA256) and deduplicates on `(source_type, source_event_id)`.
- **Payment Link Execution:** `RazorpayAdapter.execute_payment_link()` posts `{amount, currency, reference_id, description}` to `https://api.razorpay.com/v1/payment_links`, embedding `"Recovery Action {action_id}"` in `description`.
- **Verification:** `VerificationEngine` matches `payment_link.paid` webhooks by `external_reference` (or `idempotency_key`) and verifies non-null `amount`, exact `currency`, and exact `amount_minor` before closing the case as `RECOVERED`.
