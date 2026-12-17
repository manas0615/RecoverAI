# n8n Workflow Orchestration

RecoverAI includes an optional Docker Compose n8n sidecar (`n8n/compose.yaml`) and 5 workflow definitions (`workflows/n8n/`).

---

## 1. Sidecar Setup (`n8n/compose.yaml`)
- **Image:** `docker.n8n.io/n8nio/n8n:1.76.3` on port `5678`
- **Environment:** `RECOVERAI_API_URL=http://host.docker.internal:8000`, `N8N_API_KEY=${N8N_API_KEY}`
- **Volume:** Mounts `../workflows` to `/workflows` inside the container.

## 2. Workflow Definitions (`workflows/n8n/`)
- `human-approval.json`: Handles `ESCALATED` cases triggered by `RecoveryActionService._trigger_n8n("human-approval", ...)` and resumes approved actions via `POST /mcp/execute` (`resume_recovery_action`).
- `payment-recovery.json`: Triggered by `RecoveryActionService._trigger_n8n("payment-recovery", ...)` after Payment Link creation.
- `payment-verification.json`: Orchestrates verification checks.
- `customer-notification.json`: Customer notification workflow template.
- `error-handler.json`: Error handling workflow template.

## 3. Limitations
- Workflows must be manually imported and activated in the n8n UI (`http://localhost:5678`).
- If `N8N_BASE_URL` is unset or n8n is offline, `RecoveryActionService._trigger_n8n()` logs `WORKFLOW_TRIGGER_FAILED` without rolling back the recovery action, and operators can still approve escalated actions directly in the React console (`/approvals`).
