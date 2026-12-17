# Closed-Loop Recovery Mechanism

> [!NOTE]
> For the complete state-machine and lifecycle specification, see [Recovery Lifecycle](RECOVERY_LIFECYCLE.md).

RecoverAI treats a failed recovery attempt as a correlated input to the originating `RecoveryCase` rather than spawning duplicate cases.

## Mechanism
1. **Execution:** `RazorpayAdapter` embeds `"Recovery Action {action_id}"` in the Payment Link `description` and `action_id` in `reference_id`.
2. **Failure:** If payment on that link fails, Razorpay sends a `payment.failed` webhook containing the `description`.
3. **Correlation:** `RecoveryCaseManager` parses `"Recovery Action {action_id}"`, marks that `RecoveryAction` as `VERIFIED_FAILURE`, appends the event to the original case, and transitions `VERIFYING` → `PLANNING`.
4. **Replanning:** When `ENABLE_CLOSED_LOOP_RECOVERY=True`, `analyze_case` runs with `prior_recovery_actions` in context.
5. **Bounded Stop:** `PolicyEngine` enforces `max_attempts_per_case` (default `3`), returning `SUPPRESS` (`ATTEMPT_LIMIT_REACHED`) once exhausted.

## Action Status Diagram

```mermaid
stateDiagram-v2
    [*] --> PROPOSED : AI Analysis
    PROPOSED --> AUTHORIZED : Policy APPROVE + claim_for_execution
    PROPOSED --> ESCALATED : Policy ESCALATE
    PROPOSED --> CANCELLED : Policy DENY/SUPPRESS or Abort

    ESCALATED --> AUTHORIZED : Human Approval Override
    AUTHORIZED --> EXECUTING : RazorpayExecutionService
    EXECUTING --> VERIFICATION_PENDING : Provider Responded
    EXECUTING --> EXECUTION_UNKNOWN : Timeout / Network Error

    VERIFICATION_PENDING --> VERIFIED_SUCCESS : payment_link.paid Webhook
    VERIFICATION_PENDING --> VERIFIED_FAILURE : payment.failed Webhook (Closed Loop)

    VERIFIED_FAILURE --> PROPOSED : Replan (Attempts < Max)
    VERIFIED_FAILURE --> [*] : Stop (Attempts >= Max)

    VERIFIED_SUCCESS --> [*]
    CANCELLED --> [*]
```
