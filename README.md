<div align="center">

# RecoverAI

### Bounded AI Revenue Recovery Prototype

**Razorpay Test Mode · Deterministic Policy Gating · Closed-Loop Verification**

> **AI diagnoses and proposes. Deterministic policy constrains. Razorpay executes in Test Mode. Independent verification proves.**

</div>

---

## Overview

RecoverAI is an engineering prototype for **bounded revenue recovery** on failed payments. When a payment fails, blindly retrying it risks duplicate charges, gateway throttling, or customer friction—while handing autonomous financial execution to an LLM introduces hallucination and runaway-loop risks.

RecoverAI separates **AI-assisted diagnosis** from **deterministic financial authority**:
1. **Ingests** Razorpay `payment.failed` webhooks with HMAC-SHA256 signature verification and idempotent event persistence.
2. **Diagnoses** failure context using a multi-provider LLM Gateway (defaulting to `gemini-3.6-flash`, with Groq, Hugging Face, and deterministic fallback).
3. **Constrains** every proposed intervention through a deterministic `PolicyEngine` (hard safety invariants, attempt limits, systemic degradation suppression, and high-value escalation).
4. **Executes** approved `CREATE_PAYMENT_LINK` actions exclusively against **Razorpay Test Mode**, embedding a deterministic `RecoveryActionId` tag for closed-loop correlation.
5. **Verifies** recovery outcomes independently from `payment_link.paid` webhooks by matching external references, currency, and exact minor-unit amounts.

> [!IMPORTANT]
> **Prototype Status:** RecoverAI is a local engineering prototype. All Razorpay integrations are strictly gated to **Test Mode** (`RAZORPAY_MODE=test`), and it is not intended for production financial processing.

---

## Problem & Solution

| Failure Scenario | Naive Automation Risk | RecoverAI Behavior |
|:---|:---|:---|
| **Transient gateway/network error** | Blindly retrying immediately fails or triggers rate limits | Evaluates failure context and proposes bounded recovery actions |
| **Repeated recovery link failures** | Infinite retry loops or duplicate case creation | Correlates `Recovery Action {action_id}` back to the original case and halts at `max_attempts_per_case` (default `3`) |
| **High-value failure (> ₹40,000)** | Automated execution without oversight increases fraud/error exposure | Deterministically routes to `ESCALATE` for human approval via `/approvals` or n8n |
| **Systemic gateway degradation** | Retrying during outages amplifies gateway load | `PolicyEngine` overrides mutating actions with `SUPPRESS` when `SYSTEMIC_DEGRADATION` is detected |
| **Payment link created ≠ paid** | Treating link creation as recovered revenue inflates metrics | Counts recovery only after `VerificationEngine` validates `payment_link.paid` with exact amount and currency |
| **Malformed or missing webhook amount** | Falsely marking a case as recovered | Fails closed to `VerifiedState.UNKNOWN` (`EXECUTION_UNKNOWN` / `VERIFICATION_PENDING`) |
| **Provider timeout during execution** | Blind retry creates duplicate payment links | Transitions action to `EXECUTION_UNKNOWN` and quarantines it from automatic retries |

---

## Core Architectural Principles

1. **Zero-Trust AI Boundary:** `RevenueIntelligenceAnalyzer` and `ConcreteLLMGateway` have no authority to mutate financial state or call Razorpay. Their `InterventionPlan` is treated as an untrusted proposal.
2. **Single Authoritative Execution Path:** `RecoveryActionService.execute_action()` is the only path that claims an action (`claim_for_execution`), generates an idempotency key, and invokes `RazorpayExecutionService`.
3. **Closed-Loop Action Correlation:** `RazorpayAdapter` embeds `Recovery Action {action_id}` in the Payment Link `description` and `action_id` in `reference_id`. Subsequent `payment.failed` webhooks on that link update the existing case rather than spawning a new case.
4. **Fail-Closed Verification:** `VerificationEngine` requires a matching `payment_link.paid` webhook with non-null `amount` and exact `currency` and `amount_minor` equality against `case.amount_at_risk`.

---

## Technology Stack

| Layer | Technologies (Verified in Manifests) |
|:---|:---|
| **Backend** | Python >= 3.11, FastAPI (`>=0.141.1`), Pydantic (`>=2.13.4`), `pydantic-settings`, Uvicorn |
| **Frontend** | React 19 (`^19.2.8`), TypeScript (`~6.0.2`), Vite (`^8.2.2`), React Router (`^7.18.3`), Tailwind CSS (`^4.3.3`), Recharts (`^3.10.1`) |
| **Intelligence** | `ConcreteLLMGateway` (Gemini `gemini-3.6-flash` default, Groq `llama-3.3-70b-versatile`, Hugging Face `meta-llama/Llama-3.3-70B-Instruct`, deterministic fallback `deterministic_1.0`) |
| **Persistence** | SQLite (WAL mode, foreign keys enabled, sequential `.sql` migrations) |
| **Provider & Orchestration** | Razorpay Test Mode REST API (`/v1/payment_links`), MCP tool registry (`/mcp/execute`), n8n Docker Compose sidecar |
| **Testing & Tooling** | Pytest, Vitest, Ruff, Mypy, Oxlint |

---

## High-Level Architecture

```mermaid
flowchart TD
    RZWH["Razorpay Webhooks<br/>POST /webhooks/razorpay/{merchant_id}"] --> INGEST["WebhookIngestionService<br/>HMAC-SHA256 + Dedup"]
    INGEST --> CM["RecoveryCaseManager"]
    CM --> RIA["RevenueIntelligenceAnalyzer"]
    RIA --> GW["ConcreteLLMGateway<br/>Gemini / Groq / HF / Fallback"]
    GW --> PLAN["InterventionPlan<br/>(Untrusted Proposal)"]

    subgraph TrustBoundary["Deterministic Trust Boundary"]
        PE["PolicyEngine<br/>Invariants, Limits, Thresholds"]
        RAS["RecoveryActionService<br/>Atomic Claim + Idempotency"]
        VE["VerificationEngine<br/>Exact Amount & Currency Match"]
    end

    PLAN -.->|"Evaluated by"| PE
    PE -->|"APPROVE"| RAS
    PE -->|"ESCALATE"| N8N["n8n / Human Approval Queue"]
    N8N -->|"resume_recovery_action"| MCP["MCP Registry (/mcp/execute)"]
    MCP --> RAS
    RAS --> RZA["RazorpayAdapter<br/>(Test Mode Only)"]
    RZA -->|"POST /v1/payment_links"| RZP["Razorpay Test Mode API"]
    RZP -->|"payment_link.paid"| RZWH
    INGEST -->|"PAYMENT_LINK_PAID"| VE
    VE -->|"Verified"| DB[("SQLite DB (WAL)")]
    CM --> DB
    RAS --> DB
```

---

## Recovery Lifecycle

```mermaid
flowchart LR
    A["Payment Failure<br/>(payment.failed)"] --> B["HMAC Ingestion &<br/>Deduplication"]
    B --> C{"Existing Recovery<br/>Action Tag?"}
    C -->|"Yes"| D["Mark Action VERIFIED_FAILURE<br/>Re-enter PLANNING"]
    C -->|"No"| E["Create/Update Case<br/>(DETECTED -> PLANNING)"]
    D --> F["AI Analysis<br/>(Gemini or Fallback)"]
    E --> F
    F --> G["Deterministic<br/>PolicyEngine"]
    G -->|"DENY / SUPPRESS"| H["Close Case<br/>(SUPPRESSED)"]
    G -->|"ESCALATE"| I["Human Approval<br/>(/approvals or n8n)"]
    G -->|"APPROVE"| J["RecoveryActionService<br/>Create Payment Link"]
    I -->|"Approved"| J
    J -->|"Timeout / Network Err"| K["EXECUTION_UNKNOWN<br/>(Quarantined)"]
    J -->|"plink_xxx Created"| L["VERIFYING<br/>(Wait for Webhook)"]
    L -->|"payment_link.paid<br/>Exact Match"| M["CLOSED<br/>(RECOVERED)"]
    L -->|"Recovery Payment Failed"| D
```

---

## Application Showcase

Screenshots captured from the running local RecoverAI operator console (`1440×900` viewport, seeded local SQLite database):

### Recovery Command Center (Dashboard)
![RecoverAI Dashboard](docs/screenshots/dashboard.png)
*Main overview displaying aggregate recovered revenue, revenue at risk, pending approvals, recovery rate, priority case evidence, and policy checks.*

### Recovery Cases Queue & Case Detail
![Recovery Cases](docs/screenshots/recovery-cases.png)
*Filterable queue of failed payment cases showing amounts at risk, AI recommendations, current workflow stages, and statuses.*

![Case Detail](docs/screenshots/case-detail-recovered.png)
*Case detail view showing observed evidence, recommendation provenance, policy decision, and the chronological audit timeline.*

### Audit Trail & Analytics
![Audit Trail](docs/screenshots/audit-trail.png)
*Append-only audit event inspector tracing every state transition, policy decision, and verification record.*

![Analytics](docs/screenshots/analytics.png)
*Analytics dashboard separating verified recovery rates, outcome distributions, recommendation sources, and verification outcomes.*

> See [Frontend Architecture](docs/FRONTEND_ARCHITECTURE.md) for additional views including the Approval Queue, Execution Queue, and Verification Queue.

---

## Security & Policy Boundaries

- **Webhook Integrity:** `WebhookVerifier` validates `X-Razorpay-Signature` via constant-time HMAC-SHA256 over raw request bytes (`HTTP 400` on missing/invalid signature).
- **Idempotency:** `revenue_events` enforces a unique index on `(source_type, source_event_id)` and `recovery_actions` enforces unique `idempotency_key` and `(case_id, action_type, attempt_number)` constraints.
- **API Key Separation:** Read/operator endpoints require `X-API-Key` matching `FRONTEND_API_KEY` (or `N8N_API_KEY`), while `/mcp/execute` strictly requires `N8N_API_KEY` (`HTTP 403` if called with the frontend key).
- **Rate Limiting:** Mutating/analysis endpoints (`/mcp/execute`, `/analyze`, `/approve`, `/abort`) use an in-memory per-IP `RateLimiter` (default `5` calls per `60` seconds).
- **Test Mode Guard:** `RazorpayAdapter` rejects execution (`FAILED_BEFORE_SEND`) unless `RAZORPAY_MODE == "test"`.

---

## Testing, Benchmark & Evidence Summary

RecoverAI separates engineering verification, synthetic scale simulation, and live Test Mode evidence:

| Evidence Class | What It Demonstrates | Link |
|:---|:---|:---|
| **Automated Tests** | Local run of `tests/unit` + `tests/integration`: **236 passed, 8 failed** (244 total). Frontend Vitest: **9 passed, 6 failed** (15 total). CI runs Ruff, Mypy, and Pytest on `main`. | [Testing & Evaluation](docs/TESTING_AND_EVALUATION.md) |
| **Synthetic Benchmark (Seed 42)** | 1,500-scenario deterministic simulation (`llm_gateway=None`) comparing L0–L3. L3 achieved 47.5% simulated recovery rate (₹2,709,921.81 simulated gross) with **0 policy violations** vs. L1's 519 violations. | [Frozen Benchmark Report](docs/reports/benchmark_1500_seed42.md) |
| **Razorpay Test Mode (A001–A005)** | Live Test Mode executions proving end-to-end link creation/verification and documenting real defects discovered during testing (A003 correlation bug, A005 threshold wiring gap). | [Razorpay Evidence](evidence/razorpay/README.md) |
| **Adversarial QA Audit** | Offline red-team findings that uncovered and drove fixes for broken closed-loop correlation and missing-amount verification bypass. | [Adversarial Findings](evidence/adversarial/README.md) |
| **AI Evaluation** | Validates Gemini prompt/JSON/fallback integration; live 1,500-case AI evaluation is blocked by Free Tier `429` quota limits. | [AI Evaluation](evidence/ai-evaluation/README.md) |

---

## Local Setup

1. **Prerequisites:** Python 3.11+, [`uv`](https://docs.astral.sh/uv/), Node.js 18+, and optionally Docker Desktop (for n8n).
2. **Install & Configure:**
   ```powershell
   .\scripts\setup.ps1
   cd frontend; npm install; cd ..
   ```
   Copy `frontend/.env.example` to `frontend/.env` and configure `.env` with `RAZORPAY_MODE=test`, Test Mode credentials, and `GEMINI_API_KEY`.
3. **Seed Demo Data & Start:**
   ```powershell
   uv run python scripts/reset_demo_db.py --development-demo-reset-confirm
   uv run python scripts/seed_demo_data.py
   uv run python -m uvicorn recoverai.api.main:app --reload --port 8000
   ```
   In a second terminal:
   ```powershell
   cd frontend; npm run dev
   ```
   Open `http://localhost:5173/`.

See [Getting Started](docs/GETTING_STARTED.md) for the full runbook and troubleshooting.

---

## Documentation Navigation

- [Documentation Index](docs/README.md)
- [Engineering Design](DESIGN.md)
- [Getting Started](docs/GETTING_STARTED.md)
- [System Architecture](docs/SYSTEM_ARCHITECTURE.md)
- [Backend Architecture](docs/BACKEND_ARCHITECTURE.md)
- [Frontend Architecture](docs/FRONTEND_ARCHITECTURE.md)
- [API Reference](docs/API_REFERENCE.md)
- [Data Model](docs/DATA_MODEL.md)
- [Recovery Lifecycle](docs/RECOVERY_LIFECYCLE.md)
- [Policy Engine](docs/POLICY_ENGINE.md)
- [Security](docs/security.md)
- [Failure Handling](docs/FAILURE_HANDLING.md)
- [Testing & Evaluation](docs/TESTING_AND_EVALUATION.md)
- [Limitations](docs/LIMITATIONS.md)
- Integrations: [Razorpay](docs/integrations/RAZORPAY.md) · [Gemini / LLM Gateway](docs/integrations/GEMINI.md) · [MCP](docs/integrations/MCP.md) · [n8n](docs/integrations/N8N.md)
- Evidence & Reports: [Evidence Index](evidence/README.md) · [Historical Reports](docs/reports/README.md)

---

## Known Limitations

- **Test Mode Only:** `RazorpayAdapter` refuses to execute when `RAZORPAY_MODE != "test"`.
- **Single-Node SQLite:** Uses local SQLite (`recoverai.db`) and an in-memory `RateLimiter` (`history` dict keyed by `request.client.host`).
- **Frontend Auth Model:** `VITE_API_KEY` (`test_frontend_key_default`) is bundled in client JS and is a lightweight prototype credential, not a confidential secret.
- **Unimplemented Action Adapters:** `PolicyEngine` allows `WAIT`, `CREATE_PAYMENT_LINK`, `SEND_PAYMENT_LINK_NOTIFICATION`, `PAYMENT_LINK_REMINDER`, `SUPPRESS`, and `ESCALATE`, but `RazorpayAdapter` only implements `CREATE_PAYMENT_LINK`.
- **Current Test Failures:** On the current local checkout, 8 backend integration tests and 6 frontend Vitest tests fail due to code/test drift (documented in [Limitations](docs/LIMITATIONS.md)).

---

## License

RecoverAI's original project code and documentation are released under the [MIT License](LICENSE).

Third-party dependencies, libraries, fonts, and external assets remain subject to their respective licenses and copyright notices.
