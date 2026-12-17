# Engineering Design

RecoverAI is architected around a strict separation of concerns between AI-assisted intelligence and deterministic financial execution. It is implemented as a modular Python monolith (FastAPI + SQLite) with a React operator console and optional MCP/n8n orchestration.

## System Boundaries

1. **Ingestion & Correlation (`recoverai/ingestion/`, `recoverai/application/case_manager.py`)**:
   Verifies inbound Razorpay webhook HMAC-SHA256 signatures over raw request bytes, normalizes payloads into `RevenueEvent` domain objects, enforces database-level deduplication, and correlates recovery failures back to existing cases via `Recovery Action {action_id}`.
2. **Intelligence (`recoverai/intelligence/`, `recoverai/llm_gateway/`)**:
   Extracts telemetry features, computes a deterministic baseline `RiskAssessment`, and queries `ConcreteLLMGateway` (with deterministic fallback `deterministic_1.0`) to produce a `CauseAssessment` and `InterventionPlan`. This layer has **no authority** to execute actions or modify monetary values.
3. **Policy Trust Boundary (`recoverai/policy/engine.py`)**:
   `PolicyEngine.evaluate()` validates every `InterventionPlan` against hard system invariants (financial sanity, terminal case check, `EXECUTION_UNKNOWN` check, duplicate active action check, action eligibility), contextual systemic degradation rules, attempt limits (`max_attempts_per_case=3`), and high-value thresholds (`high_value_threshold_inr=4000000` minor units / ₹40,000).
4. **Execution Boundary (`recoverai/application/action_service.py`, `recoverai/integrations/razorpay/`)**:
   `RecoveryActionService.execute_action()` is the single authoritative execution path. It re-evaluates policy, atomically claims the action (`claim_for_execution`), assigns a SHA-256 `idempotency_key`, and delegates to `RazorpayExecutionService` and `RazorpayAdapter` (strictly gated to `mode == "test"`).
5. **Independent Verification (`recoverai/verification/engine.py`)**:
   `VerificationEngine.reconcile_case()` processes `payment_link.paid` webhooks and verifies external reference, non-null `amount`, exact `currency`, and exact `amount_minor` equality before closing a case as `RECOVERED`.

## Data & Event Flow

### Case Analysis & Execution Flow
1. A `payment.failed` webhook arrives at `POST /webhooks/razorpay/{merchant_id}` (or an operator triggers `POST /recovery-cases/{case_id}/analyze`).
2. `RecoveryCaseManager` creates or updates the `RecoveryCase` in `PLANNING` state.
3. `RevenueIntelligenceAnalyzer.analyze()` produces `(risk, cause, plan)` and records `LLM_RECOMMENDATION_CREATED` in `audit_events`.
4. `PolicyEngine.evaluate()` returns a `PolicyDecision` (`APPROVE`, `ESCALATE`, `SUPPRESS`, or `DENY`).
5. If `APPROVE` (or `ESCALATE`, which transitions the action to `ESCALATED` and optionally triggers n8n `human-approval`), `RecoveryActionService.execute_action()` runs. On `DENY` or `SUPPRESS`, the case is closed as `SUPPRESSED`; on `WAIT`, the case moves to `UNKNOWN`.
6. When `RazorpayAdapter` creates a Payment Link, the action moves to `VERIFICATION_PENDING` and the case moves to `VERIFYING`.

### Closed-Loop Failure Correlation
1. If a customer attempts to pay a recovery Payment Link and fails, Razorpay sends a `payment.failed` webhook.
2. `RecoveryCaseManager.create_or_update_from_event()` inspects `payload.payment.entity.description` for `"Recovery Action {action_id}"`.
3. If matched, it marks that `RecoveryAction` as `VERIFIED_FAILURE`, appends the event to the original `RecoveryCase`, and transitions the case from `VERIFYING` back to `PLANNING` for bounded replanning—without creating a duplicate case.

## State Ownership & Persistence

State is persisted in SQLite (`recoverai.db` by default) in WAL mode with `PRAGMA foreign_keys = ON`.
- **Aggregate Root (`RecoveryCase`)**: Tracks `status` (`OPEN` / `CLOSED`), `workflow_state` (`CaseWorkflowState`), `outcome_type`, `amount_at_risk`, and optimistic locking `version`.
- **Mutable Attempt (`RecoveryAction`)**: Tracks `PROPOSED` → `AUTHORIZED` → `EXECUTING` → `VERIFICATION_PENDING` (or `EXECUTION_UNKNOWN`, `ESCALATED`, `CANCELLED`) → `VERIFIED_SUCCESS` / `VERIFIED_FAILURE`.
- **Append-Only Logs**: `revenue_events` (deduplicated by `(source_type, source_event_id)`) and `audit_events` (recording actors, state transitions, and decision metadata).

## Concurrency & Execution Safety

- **Atomic Action Claim**: `RecoveryActionRepository.claim_for_execution()` executes a conditional SQLite `UPDATE recovery_actions SET status = 'AUTHORIZED' WHERE action_id = ? AND status IN (...)` and verifies `cur.rowcount == 1`.
- **Idempotency Constraints**: Unique indexes on `revenue_events(source_type, source_event_id)`, `recovery_actions(idempotency_key)`, and `recovery_actions(case_id, action_type, attempt_number)`.
- **Test Mode Enforcement**: `RazorpayAdapter` returns `FAILED_BEFORE_SEND` if `mode != "test"` and blocks live HTTP calls during `ENVIRONMENT=test` unless `ALLOW_REAL_RAZORPAY=1` is explicitly set.

## MCP & n8n Orchestration

`recoverai/mcp/server.py` registers 15 tools (`READ`, `ANALYZE`, `ACT`) exposed via `POST /mcp/execute` (protected by `require_n8n_key` and `RateLimiter`). High-value escalations and payment-recovery workflows in `workflows/n8n/` use `resume_recovery_action` after human approval, ensuring all executions still pass through `RecoveryActionService` and `PolicyEngine`.
