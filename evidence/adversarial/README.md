# Adversarial & Red-Team Validation

This directory documents the results of an offline, hostile QA audit performed against the RecoverAI repository to validate the integrity of its trust boundaries.

## Test Scope
- API payload manipulation
- Provider webhook spoofing
- Race conditions / concurrency
- AI hallucination and malformed output handling

## Critical Engineering Findings

The audit discovered two structural defects in the prototype implementation, both of which were patched and covered by regression tests:

### 1. Broken Recovery-Loop Correlation
- **Threat Vector:** If closed-loop tracking breaks, `PolicyEngine` cannot track attempt history accurately across failed recovery links.
- **Defect Found:** The Razorpay adapter was not injecting the strict `Recovery Action {action_id}` tag into the payment link `description`.
- **Fix Applied:** `RazorpayAdapter` now injects `"Recovery Action {action_id}"` in `description`, and `RecoveryCaseManager` parses it to map failures back to the originating `RecoveryAction`.
- **Regression Status:** Covered by `tests/integration/test_recovery_loop.py`.

### 2. Missing Amount Verification Bypass
- **Threat Vector:** A malformed webhook lacking `amount` metadata could bypass value-matching logic.
- **Defect Found:** `VerificationEngine._verify_payment_link` lacked a null-check for `matching_event.amount`.
- **Fix Applied:** `_verify_payment_link` now fails closed: if `amount` is missing or `currency`/`amount_minor` mismatches `case.amount_at_risk`, it returns `VerifiedState.UNKNOWN`.
- **Regression Status:** Covered by `tests/unit/verification/test_engine.py`.

## Validated Protections
- **Duplicate Webhook Delivery:** Blocked via SQLite unique index `idx_revenue_events_source` on `(source_type, source_event_id)`.
- **Concurrent Double-Execution:** Blocked via conditional SQLite `UPDATE` in `RecoveryActionRepository.claim_for_execution()`.
- **High-Value Policy Bypass:** Blocked by `PolicyEngine` `HIGH_VALUE_ACTION` escalation rule.
- **Malformed AI Output:** Caught by JSON/Pydantic validation in `ConcreteLLMGateway`, falling back to `deterministic_1.0`.
