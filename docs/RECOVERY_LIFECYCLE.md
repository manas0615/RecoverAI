# Recovery Lifecycle & Closed-Loop Architecture

RecoverAI implements a closed-loop recovery lifecycle that treats failed recovery attempts as correlated inputs to the originating case rather than spawning duplicate cases.

---

## 1. End-to-End Lifecycle

1. **Payment Failure & Webhook Ingestion**: Razorpay sends `payment.failed` to `POST /webhooks/razorpay/{merchant_id}`. `WebhookVerifier` validates `X-Razorpay-Signature`, `RazorpayNormalizer` maps it to a `RevenueEvent`, and `RevenueEventRepository` persists it (deduplicated on `(source_type, source_event_id)`).
2. **Case Creation or Closed-Loop Correlation**: `RecoveryCaseManager.create_or_update_from_event()` checks `payload.payment.entity.description`:
   - If it starts with `"Recovery Action {action_id}"`, it locates the originating `RecoveryAction`, marks it `VERIFIED_FAILURE`, records `VERIFICATION_COMPLETED`, attaches the event to the original case, and transitions the case from `VERIFYING` back to `PLANNING`.
   - Otherwise, it creates or updates a `RecoveryCase` (`case_{source_event_id or event_id}`).
3. **AI Analysis**: If `ENABLE_CLOSED_LOOP_RECOVERY=True` and `workflow_state == "PLANNING"`, `analyze_case` runs in a background task. `RevenueIntelligenceAnalyzer` extracts features, computes deterministic risk, and queries `ConcreteLLMGateway` (with deterministic fallback) for cause and intervention candidates.
4. **Deterministic Policy Evaluation**: `PolicyEngine.evaluate()` returns `APPROVE`, `ESCALATE`, `SUPPRESS`, or `DENY`.
   - `DENY` / `SUPPRESS`: Case is closed with `RecoveryOutcomeValue.SUPPRESSED`.
   - `WAIT`: Case transitions to `CaseWorkflowState.UNKNOWN`.
   - `APPROVE` / `ESCALATE`: Creates a `RecoveryAction` (`PROPOSED`) with `plan_snapshot` and calls `RecoveryActionService.execute_action()`.
5. **Authorization & Execution**: `RecoveryActionService` re-evaluates policy. If `ESCALATE`, the action transitions to `ESCALATED` and optionally triggers n8n `human-approval`. If `APPROVE`, `claim_for_execution` atomically sets `AUTHORIZED`, assigns a SHA-256 `idempotency_key`, and `RazorpayAdapter` calls `POST /v1/payment_links` (Test Mode), transitioning the action to `VERIFICATION_PENDING` and the case to `VERIFYING`.
6. **Independent Verification**: When `payment_link.paid` arrives, `VerificationEngine.reconcile_case()` matches the event to the action by `external_reference` (or `idempotency_key` for `EXECUTION_UNKNOWN`), checks non-null `amount`, exact `currency`, and exact `amount_minor` equality, and closes the case as `RECOVERED`.

---

## 2. CaseWorkflowState Machine (`recoverai/state_machine/engine.py`)

```mermaid
stateDiagram-v2
    [*] --> DETECTED
    DETECTED --> ENRICHING
    DETECTED --> CLOSED

    ENRICHING --> ASSESSED
    ENRICHING --> UNKNOWN
    ENRICHING --> CLOSED

    ASSESSED --> PLANNING
    ASSESSED --> CLOSED

    PLANNING --> POLICY_REVIEW
    PLANNING --> CLOSED

    POLICY_REVIEW --> WAITING_APPROVAL
    POLICY_REVIEW --> EXECUTING
    POLICY_REVIEW --> CLOSED

    WAITING_APPROVAL --> EXECUTING
    WAITING_APPROVAL --> CLOSED

    EXECUTING --> VERIFYING
    EXECUTING --> UNKNOWN
    EXECUTING --> CLOSED

    VERIFYING --> EXECUTING
    VERIFYING --> PLANNING : Recovery Payment Failed
    VERIFYING --> UNKNOWN
    VERIFYING --> CLOSED

    UNKNOWN --> VERIFYING
    UNKNOWN --> CLOSED

    CLOSED --> [*]
```

*Note: `RecoveryStateMachine` enforces `ALLOWED_TRANSITIONS` and blocks blind transitions from `UNKNOWN` to `EXECUTING` (`UnknownStateError`). `RecoveryCaseManager` also directly transitions `VERIFYING` → `PLANNING` when a correlated recovery failure arrives.*

---

## 3. RecoveryAction Status Lifecycle

```mermaid
stateDiagram-v2
    [*] --> PROPOSED
    PROPOSED --> AUTHORIZED : Policy APPROVE + claim_for_execution
    PROPOSED --> ESCALATED : Policy ESCALATE
    PROPOSED --> CANCELLED : Policy DENY/SUPPRESS or Abort

    ESCALATED --> AUTHORIZED : Human Approval Override
    ESCALATED --> CANCELLED : Operator Abort

    AUTHORIZED --> EXECUTING : RazorpayExecutionService
    EXECUTING --> VERIFICATION_PENDING : Provider Responded (Success or Rejected)
    EXECUTING --> EXECUTION_UNKNOWN : Timeout / Network Error
    EXECUTING --> ESCALATED : FAILED_BEFORE_SEND

    VERIFICATION_PENDING --> VERIFIED_SUCCESS : payment_link.paid Exact Match
    VERIFICATION_PENDING --> VERIFIED_FAILURE : Provider Rejected or Correlated Failure
    EXECUTION_UNKNOWN --> VERIFIED_SUCCESS : Reconciled via idempotency_key
```

---

## 4. Duplicate Event Handling

- **Webhook Deduplication:** `revenue_events` has a partial unique index `idx_revenue_events_source` on `(source_type, source_event_id) WHERE source_event_id IS NOT NULL`. Replays raise `DuplicateEntityError` → `DuplicateWebhookEvent`, and the API returns `200 OK` with `{"status": "duplicate"}`.
- **Action Concurrency:** `RecoveryActionRepository.claim_for_execution()` performs a conditional `UPDATE` checking `status IN ('PROPOSED', 'ESCALATED')` and `cur.rowcount == 1`, preventing concurrent double-execution.
