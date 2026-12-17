# Backend Architecture

The RecoverAI backend (`recoverai/`) is structured as a layered modular monolith in Python >= 3.11.

---

## Module Breakdown

### 1. Application Entry & API (`recoverai/api/`, `recoverai/main.py`, `recoverai/config.py`)
- `recoverai/config.py`: `Settings` (`pydantic_settings.BaseSettings`) loading `.env` configuration.
- `recoverai/api/main.py`:
  - `AppContainer`: Wires `TransactionManager`, repositories, `PolicyEngine`, `ConcreteLLMGateway`, `RazorpayAdapter`, `RazorpayExecutionService`, `VerificationEngine`, `RecoveryActionService`, `RevenueIntelligenceAnalyzer`, `RecoveryCaseManager`, `MCPToolRegistry`, and `WebhookIngestionService`.
  - `lifespan`: Runs startup reconciliation for pending verifications and unprocessed `PAYMENT_FAILED` events.
  - `RateLimiter`: In-memory sliding-window rate limiter keyed by `request.client.host`.
  - FastAPI routes for health, recovery cases, analysis, approvals, abort, analytics, audit, Razorpay webhooks, and MCP execution.
- `recoverai/api/security.py`: `require_frontend_key` and `require_n8n_key` FastAPI dependencies validating `X-API-Key`.

### 2. Domain Layer (`recoverai/domain/`)
Pure Python domain entities, enums, and value objects with zero database or HTTP dependencies:
- `case.py`: `RecoveryCase`, `RecoveryCaseStatus` (`OPEN`, `CLOSED`), `CaseWorkflowState`, `RecoveryOutcomeValue`, `RevenueSource`.
- `action.py`: `RecoveryAction`, `ActionType`, `ActionStatus`.
- `event.py`: `RevenueEvent`, `RevenueEventType`, `EventSource`, `EventSourceType`.
- `assessment.py`: `RiskAssessment`, `CauseAssessment`, `AnalysisType`.
- `plan.py`: `InterventionPlan`, `InterventionCandidate`, `CandidateStatus`.
- `policy.py`: `PolicyDecision`, `PolicyDecisionValue`.
- `verification.py`: `VerificationRecord`, `VerificationSource`, `VerifiedState`.
- `audit.py`: `AuditEvent`, `AuditEventType`, `AuditActor`, `AuditActorType`.
- `money.py`, `identifiers.py`, `evidence.py`, `merchant.py`, `customer.py`.

### 3. Application Services (`recoverai/application/`)
- `case_manager.py` (`RecoveryCaseManager`): Maps incoming `RevenueEvent`s to `RecoveryCase`s. Detects closed-loop failures when `payload.payment.entity.description` starts with `"Recovery Action "` and marks the originating `RecoveryAction` as `VERIFIED_FAILURE` without creating a new case.
- `action_service.py` (`RecoveryActionService`): The **single authoritative financial execution path**. Re-evaluates `PolicyEngine`, handles `HUMAN_APPROVAL_OVERRIDE` for `ESCALATED` actions, calls `action_repo.claim_for_execution()`, generates `idempotency_key`, invokes `RazorpayExecutionService`, and triggers n8n webhooks (`human-approval` or `payment-recovery`) when `N8N_BASE_URL` is configured.

### 4. Policy & State Machine (`recoverai/policy/`, `recoverai/state_machine/`)
- `policy/engine.py` (`PolicyEngine`): Evaluates `InterventionPlan` against deterministic invariants, systemic degradation, attempt limits, and high-value thresholds. See [Policy Engine](POLICY_ENGINE.md).
- `state_machine/engine.py` (`RecoveryStateMachine`): Enforces `ALLOWED_TRANSITIONS` for `CaseWorkflowState`, handles idempotent same-state transitions, blocks blind retries from `UNKNOWN`, and enforces terminal `CLOSED` protection.

### 5. Intelligence & LLM Gateway (`recoverai/intelligence/`, `recoverai/llm_gateway/`)
- `intelligence/analyzer.py` (`RevenueIntelligenceAnalyzer`): Extracts features from `RevenueEvent`s, computes a deterministic `RiskAssessment` baseline (`0.85` minus penalties), calls `LLMGateway` for cause and candidate actions, sanitizes evidence references against actual event IDs, calculates expected recovery value deterministically, and falls back to `_deterministic_intervention_plan` (`deterministic_1.0`) if the gateway fails.
- `llm_gateway/engine.py` (`ConcreteLLMGateway`): Builds a `RecoveryEvidenceBundle`, enforces strict JSON schemas, and iterates through configured providers (`GeminiAdapter`, `GroqAdapter`, `HuggingFaceAdapter`).

### 6. Ingestion & Provider Integration (`recoverai/ingestion/`, `recoverai/integrations/`)
- `ingestion/razorpay/signature.py` (`WebhookVerifier`): Constant-time HMAC-SHA256 verification.
- `ingestion/razorpay/normalizer.py` (`RazorpayNormalizer`): Maps Razorpay event names (`payment.failed`, `payment_link.paid`, `payment.authorized`, `payment.captured`, `payment.downtime.started`, `payment.downtime.updated`) to `RevenueEvent`.
- `ingestion/razorpay/service.py` (`WebhookIngestionService`): Coordinates verification, JSON parsing, normalization, and deduplicated persistence.
- `integrations/razorpay/adapter.py` (`RazorpayAdapter`): Calls `https://api.razorpay.com/v1/payment_links` via `urllib.request` in `test` mode only.
- `integrations/razorpay/service.py` (`RazorpayExecutionService`): Wraps adapter calls and maps results to `ActionStatus` (`VERIFICATION_PENDING`, `EXECUTION_UNKNOWN`, `ESCALATED`).

### 7. Verification, Persistence, MCP & Evaluation
- `verification/engine.py` (`VerificationEngine`): Reconciles `VERIFYING`/`UNKNOWN` cases against `PAYMENT_LINK_PAID` events.
- `persistence/`: `TransactionManager` (SQLite WAL + migrations `001`–`004`), `mappers.py`, and 6 repositories (`action`, `audit`, `case`, `event`, `policy`, `verification`).
- `mcp/`: `MCPToolRegistry`, `schemas.py`, `handlers.py`, `server.py` (15 registered tools).
- `evaluation/`: Synthetic scenario simulator, strategies (`L0`–`L3`, `HybridLiveGeminiStrategy`), and benchmark runners (`benchmark.py`, `benchmark_phase2.py`, `benchmark_phase4.py`).
