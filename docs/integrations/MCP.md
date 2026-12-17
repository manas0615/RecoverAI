# MCP (Model Context Protocol) Tools

RecoverAI exposes 15 typed tools via `MCPToolRegistry` (`recoverai/mcp/server.py`) and `POST /mcp/execute` (`recoverai/api/main.py`).

---

## Authentication Boundary
- `POST /mcp/execute` requires `require_n8n_key` (`X-API-Key` == `N8N_API_KEY`) and is subject to `RateLimiter`.
- Requests using `FRONTEND_API_KEY` are rejected with `HTTP 403 Insufficient role for this endpoint`.

---

## Registered Tools (`create_mcp_registry`)

| Category | Tool Name | Risk | Policy / Verification Flags |
|:---|:---|:---|:---|
| **READ** | `get_recovery_case` | LOW | — |
| **READ** | `get_payment` | LOW | — |
| **READ** | `get_order` | LOW | — |
| **READ** | `get_payment_link` | LOW | — |
| **READ** | `get_customer_context` | LOW | — |
| **READ** | `get_recovery_history` | LOW | — |
| **READ** | `get_system_health` | LOW | — |
| **ANALYZE** | `assess_recovery_case` | LOW | — |
| **ANALYZE** | `analyze_root_cause` | LOW | — |
| **ANALYZE** | `rank_interventions` | LOW | — |
| **ACT** | `create_payment_link` | HIGH | `requires_policy`, `requires_verification`, `idempotency_required` |
| **ACT** | `send_payment_link_notification` | MEDIUM | `requires_policy` |
| **ACT** | `cancel_payment_link` | HIGH | `requires_policy`, `requires_verification` |
| **ACT** | `escalate_recovery_case` | MEDIUM | `requires_policy` |
| **ACT** | `resume_recovery_action` | HIGH | `requires_policy`, `requires_verification`, `idempotency_required` |

---

## Error Handling (`MCPToolRegistry.execute`)
Arguments are validated with Pydantic schemas (`recoverai/mcp/schemas.py`). Failures return structured error codes (`UNKNOWN_TOOL`, `INVALID_INPUT`, `INVALID_WORKFLOW_STATE`, `NOT_FOUND`, `PROVIDER_FAILURE`, `INTERNAL_ERROR`). Note that `POST /recovery-cases/{case_id}/actions/{action_id}/approve` delegates directly to `resume_recovery_action`.
