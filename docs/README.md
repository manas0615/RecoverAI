# RecoverAI Documentation Index

Welcome to the RecoverAI technical documentation. All documentation in this directory has been audited against the current source implementation.

## Core Guides

| Document | Description |
|:---|:---|
| [Getting Started](GETTING_STARTED.md) | Prerequisites, environment setup, demo database seeding, and local startup |
| [System Architecture](SYSTEM_ARCHITECTURE.md) | System boundaries, data flow, trust model, and component topology |
| [Backend Architecture](BACKEND_ARCHITECTURE.md) | Detailed breakdown of `recoverai/` packages and responsibilities |
| [Frontend Architecture](FRONTEND_ARCHITECTURE.md) | React 19 SPA pages, components, API client, and UI screenshots |
| [API Reference](API_REFERENCE.md) | FastAPI endpoints, authentication headers, request/response schemas |
| [Data Model](DATA_MODEL.md) | SQLite schema, migrations (`001`–`004`), and domain entities |

## Core Engineering Mechanisms

| Document | Description |
|:---|:---|
| [Recovery Lifecycle](RECOVERY_LIFECYCLE.md) | End-to-end closed-loop flow, `CaseWorkflowState` transitions, and correlation |
| [Policy Engine](POLICY_ENGINE.md) | Deterministic invariants, attempt limits, systemic degradation, and high-value escalation |
| [Security](security.md) | Implemented security controls, auth boundaries, and prototype limitations |
| [Failure Handling](FAILURE_HANDLING.md) | Network timeouts, webhook handling, LLM fallbacks, and startup reconciliation |
| [Testing & Evaluation](TESTING_AND_EVALUATION.md) | Unit/integration/frontend tests, CI pipeline, synthetic benchmark, and evidence separation |
| [Limitations](LIMITATIONS.md) | Prototype constraints, Test Mode isolation, and observed implementation/test gaps |

## Integrations

| Document | Description |
|:---|:---|
| [Razorpay Integration](integrations/RAZORPAY.md) | Test Mode config, HMAC webhook ingestion, Payment Links, and verification |
| [Gemini & LLM Gateway](integrations/GEMINI.md) | Multi-provider gateway (`gemini-3.6-flash` default), structured schemas, and fallback |
| [MCP Tools](integrations/MCP.md) | 15 registered MCP tools, schemas, and `POST /mcp/execute` boundary |
| [n8n Workflows](integrations/N8N.md) | Sidecar Compose setup, workflow JSON definitions, and human approval flow |

## Evidence & Historical Reports

- [Evidence Root](../evidence/README.md) — Categorized benchmark, AI evaluation, adversarial QA, and Razorpay Test Mode evidence.
- [Historical Reports Archive](../docs/reports/README.md) — Earlier buildathon checkpoints and frozen benchmark artifact (`benchmark_1500_seed42.md`).
