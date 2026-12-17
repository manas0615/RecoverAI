# Policy Engine

The `PolicyEngine` (`recoverai/policy/engine.py`) is RecoverAI's deterministic financial trust boundary. It evaluates untrusted `InterventionPlan` proposals from `RevenueIntelligenceAnalyzer` against domain facts and returns an immutable `PolicyDecision`.

---

## Why AI Output Cannot Authorize Execution

LLMs can hallucinate action types, overestimate recovery probabilities, ignore prior failed attempts, or propose execution during gateway outages or on high-value transactions. In RecoverAI:
- `ConcreteLLMGateway` prompts explicitly forbid financial calculations.
- `PolicyEngine` is pure deterministic Python with zero LLM calls.
- `RecoveryActionService.execute_action()` **re-evaluates** `PolicyEngine` inside the execution transaction before claiming any action (`claim_for_execution`), and `RazorpayAdapter` independently asserts `decision.decision == PolicyDecisionValue.APPROVE` and `decision.case_id == action.case_id`.

---

## Evaluation Order (`PolicyEngine.evaluate`)

```mermaid
flowchart TD
    START["InterventionPlan + Case + Action History + Cause"] --> P0{"selected_action_type<br/>is None?"}
    P0 -->|"Yes"| D0["DENY: MISSING_PROPOSED_ACTION"]
    P0 -->|"No"| P1{"1.0 Financial Sanity<br/>(Currency & Value <= at_risk)"}
    P1 -->|"Fail"| D1["DENY: CURRENCY_MISMATCH /<br/>EXCEEDS_AMOUNT_AT_RISK"]
    P1 -->|"Pass"| P2{"1.1 Case CLOSED?"}
    P2 -->|"Yes"| D2["DENY: CASE_TERMINAL"]
    P2 -->|"No"| P3{"1.2 EXECUTION_UNKNOWN<br/>for same action_type?"}
    P3 -->|"Yes"| D3["DENY: UNCERTAIN_EXTERNAL_STATE"]
    P3 -->|"No"| P4{"1.3 Active action<br/>for same action_type?"}
    P4 -->|"Yes"| D4["DENY: DUPLICATE_ACTIVE_RECOVERY_ACTION"]
    P4 -->|"No"| P5{"1.4 Action in<br/>allowed_actions?"}
    P5 -->|"No"| D5["DENY: ACTION_NOT_ELIGIBLE"]
    P5 -->|"Yes"| P6{"2. SYSTEMIC_DEGRADATION<br/>& mutating action?"}
    P6 -->|"Yes"| S1["SUPPRESS: SYSTEMIC_DEGRADATION"]
    P6 -->|"No"| P7{"3.1 Mutating attempts<br/>>= max_attempts_per_case (3)?"}
    P7 -->|"Yes"| S2["SUPPRESS: ATTEMPT_LIMIT_REACHED"]
    P7 -->|"No"| P8{"3.2 amount_at_risk ><br/>high_value_threshold (₹40,000)?"}
    P8 -->|"Yes"| E1["ESCALATE: HIGH_VALUE_ACTION"]
    P8 -->|"No"| P9{"4. Proposed ESCALATE?"}
    P9 -->|"Yes"| E2["ESCALATE: AI_RECOMMENDED_ESCALATION"]
    P9 -->|"No"| A1["APPROVE: POLICY_APPROVED"]
```

---

## Rule Details

1. **Hard System Safety Invariants:**
   - **Financial Sanity:** Rejects (`DENY`) if `plan.expected_recovery_value` or any candidate's `expected_recovery_value` has a currency mismatch or exceeds `case.amount_at_risk`.
   - **Terminal Case Protection:** Rejects (`DENY`) if `case.status == RecoveryCaseStatus.CLOSED`.
   - **Uncertain External State:** Rejects (`DENY`) if any prior action of the same `action_type` is in `EXECUTION_UNKNOWN`.
   - **Duplicate Active Action:** Rejects (`DENY`) if any prior action of the same `action_type` is in `PROPOSED`, `AUTHORIZED`, `EXECUTING`, or `VERIFICATION_PENDING`.
   - **Allowed Actions:** Only `WAIT`, `CREATE_PAYMENT_LINK`, `SEND_PAYMENT_LINK_NOTIFICATION`, `PAYMENT_LINK_REMINDER`, `SUPPRESS`, and `ESCALATE` are eligible.
2. **Systemic Degradation:** If `cause.category == "SYSTEMIC_DEGRADATION"` and the proposed action is not `WAIT`, `SUPPRESS`, or `ESCALATE`, returns `SUPPRESS` (`SYSTEMIC_DEGRADATION`).
3. **Merchant-Configurable Rules (`PolicyContext`):**
   - **Attempt Limits:** Counts prior actions in `{CREATE_PAYMENT_LINK, SEND_PAYMENT_LINK_NOTIFICATION, PAYMENT_LINK_REMINDER}`. If count `>= max_attempts_per_case` (default `3`), returns `SUPPRESS` (`ATTEMPT_LIMIT_REACHED`).
   - **High-Value Escalation:** If `high_value_threshold` is set (default `40000_00` minor units / ₹40,000 via `HIGH_VALUE_THRESHOLD_INR`) and `case.amount_at_risk.amount_minor > threshold`, any non-`{ESCALATE, WAIT, SUPPRESS}` action returns `ESCALATE` (`HIGH_VALUE_ACTION`). Currency mismatch with policy threshold also returns `ESCALATE` (`CURRENCY_MISMATCH_IN_POLICY`).
4. **Human Approval Override (`RecoveryActionService`):**
   When an `ESCALATED` action is approved via `POST /recovery-cases/{case_id}/actions/{action_id}/approve` (or MCP `resume_recovery_action`), `RecoveryActionService` overrides the `ESCALATE` decision to `APPROVE` with reason `HUMAN_APPROVAL_OVERRIDE` and logs an `AuditActorType.HUMAN` event.
