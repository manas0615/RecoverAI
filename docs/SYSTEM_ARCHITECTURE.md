# System Architecture

RecoverAI is a modular Python monolith built with FastAPI and SQLite, paired with a React 19 TypeScript operator console and an optional n8n sidecar via MCP. Its central architectural goal is **zero-trust isolation between AI reasoning and financial execution**.

---

## 1. System Boundaries & Trust Model

```mermaid
flowchart TB
    subgraph External["External Systems"]
        RZP["Razorpay Test Mode API<br/>(v1/payment_links & Webhooks)"]
        LLM["LLM Providers<br/>(Gemini / Groq / HuggingFace)"]
        N8N["n8n Sidecar<br/>(Human Approval Workflows)"]
        UI["React 19 Console<br/>(localhost:5173)"]
    end

    subgraph Untrusted["Untrusted / Advisory Layer"]
        RIA["RevenueIntelligenceAnalyzer"]
        GW["ConcreteLLMGateway"]
    end

    subgraph Core["RecoverAI FastAPI Backend (localhost:8000)"]
        API["FastAPI Routes<br/>(recoverai/api/main.py)"]
        ING["WebhookIngestionService<br/>(HMAC + Dedup)"]
        CM["RecoveryCaseManager"]
        SM["RecoveryStateMachine"]

        subgraph TrustBoundary["Deterministic Financial Trust Boundary"]
            PE["PolicyEngine"]
            RAS["RecoveryActionService"]
            VE["VerificationEngine"]
        end

        MCP["MCPToolRegistry<br/>(15 Tools)"]
        DB[("SQLite WAL DB<br/>(recoverai.db)")]
    end

    UI -->|"X-API-Key (frontend)"| API
    RZP -->|"POST /webhooks/razorpay/{merchant_id}<br/>X-Razorpay-Signature"| ING
    N8N -->|"POST /mcp/execute<br/>X-API-Key (n8n)"| MCP

    ING --> CM
    API --> CM
    CM --> RIA
    RIA --> GW
    GW <--> LLM

    RIA -.->|"InterventionPlan (Untrusted)"| PE
    PE -->|"APPROVE"| RAS
    PE -->|"ESCALATE"| N8N
    MCP --> RAS
    RAS -->|"Test Mode Only"| RZP
    ING -->|"PAYMENT_LINK_PAID"| VE

    CM --> DB
    SM --> DB
    RAS --> DB
    VE --> DB
```

---

## 2. Core Architectural Layers

| Layer | Package(s) | Authority |
|:---|:---|:---|
| **API & Security** | `recoverai/api/` | HTTP routing, `X-API-Key` role checks (`require_frontend_key`, `require_n8n_key`), in-memory `RateLimiter`, CORS |
| **Ingestion** | `recoverai/ingestion/` | Constant-time HMAC-SHA256 webhook verification, payload normalization, SQLite deduplication |
| **Application** | `recoverai/application/` | Case creation/correlation (`RecoveryCaseManager`) and authoritative execution (`RecoveryActionService`) |
| **Intelligence** | `recoverai/intelligence/`, `recoverai/llm_gateway/` | Feature extraction, deterministic risk baseline, LLM cause/plan synthesis, deterministic fallback |
| **Policy** | `recoverai/policy/` | Deterministic rule evaluation (`APPROVE`, `ESCALATE`, `SUPPRESS`, `DENY`) |
| **State Machine** | `recoverai/state_machine/` | Enforces legal `CaseWorkflowState` transitions and terminal `CLOSED` protection |
| **Integrations** | `recoverai/integrations/razorpay/` | Anti-corruption adapter to Razorpay Test Mode `/v1/payment_links` |
| **Verification** | `recoverai/verification/` | Independent reconciliation of `payment_link.paid` webhooks against `amount_at_risk` |
| **Persistence** | `recoverai/persistence/` | SQLite `TransactionManager` (WAL mode, FK enforcement), sequential `.sql` migrations, repositories |
| **MCP** | `recoverai/mcp/` | 15 typed tools (`READ`, `ANALYZE`, `ACT`) invoked via `POST /mcp/execute` |

---

## 3. End-to-End Data Flow

1. **Startup Reconciliation (`lifespan` in `recoverai/api/main.py`)**:
   On startup, RecoverAI opens `AppContainer`, runs pending SQLite migrations, reconciles any cases with pending verification actions (`get_all_pending_verification`), and processes any unprocessed `PAYMENT_FAILED` events.
2. **Webhook Ingestion (`POST /webhooks/razorpay/{merchant_id}`)**:
   `WebhookIngestionService` verifies `X-Razorpay-Signature` against raw request bytes, normalizes the event, and inserts it into `revenue_events` (deduplicated by `(source_type, source_event_id)`).
   - For `PAYMENT_FAILED`: `RecoveryCaseManager` either correlates the failure to an existing `RecoveryAction` (if `description` starts with `"Recovery Action "`) or creates/updates a `RecoveryCase`. If `ENABLE_CLOSED_LOOP_RECOVERY` is `True` and `workflow_state == "PLANNING"`, it schedules `analyze_case` as a FastAPI `BackgroundTask`.
   - For `PAYMENT_LINK_PAID`: Looks up actions by `external_reference` (`plink_...`) and calls `VerificationEngine.reconcile_case()`.
3. **Analysis & Policy Gating (`POST /recovery-cases/{case_id}/analyze`)**:
   `RevenueIntelligenceAnalyzer.analyze()` produces a `RiskAssessment`, `CauseAssessment`, and `InterventionPlan`. `PolicyEngine.evaluate()` validates the plan against invariants, systemic degradation, attempt limits (`max_attempts_per_case=3`), and `high_value_threshold_inr`.
4. **Execution (`RecoveryActionService.execute_action()`)**:
   Re-evaluates `PolicyEngine` inside a transaction, atomically claims the action (`claim_for_execution`), assigns a SHA-256 `idempotency_key`, calls `RazorpayExecutionService`, and advances the case to `VERIFYING` (or records `ACTION_EXECUTION_UNKNOWN` on timeout/network failure).
5. **Verification (`VerificationEngine.reconcile_case()`)**:
   Matches `PAYMENT_LINK_PAID` events by `external_reference` (or `idempotency_key` for `EXECUTION_UNKNOWN`), checks non-null `amount`, exact `currency`, and exact `amount_minor` equality, and closes the case as `RECOVERED`.
