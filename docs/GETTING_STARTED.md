# Getting Started (Local Setup & Demo)

This guide covers setting up and running RecoverAI locally on Windows (the repository's primary development environment).

> [!IMPORTANT]
> RecoverAI is a local engineering prototype. Never use production Razorpay credentials. Always keep `RAZORPAY_MODE=test`.

---

## 1. Prerequisites

- **Python >= 3.11** (see `.python-version`)
- **[uv](https://docs.astral.sh/uv/)** (Python package and virtualenv manager)
- **Node.js >= 18** and **npm**
- **Docker Desktop** (optional; required only if running the n8n sidecar via `n8n/compose.yaml`)

---

## 2. Repository & Dependency Setup

Run the setup script from the repository root:

```powershell
.\scripts\setup.ps1
```

This runs `uv sync` and copies `.env.example` to `.env` if `.env` does not already exist.

Next, install frontend dependencies:

```powershell
cd frontend
npm install
cd ..
```

---

## 3. Environment Variables

### Backend (`.env`)

Verified against `recoverai/config.py` (`Settings`) and `recoverai/llm_gateway/config.py` (`GatewayConfig`):

| Variable | Default | Purpose |
|:---|:---|:---|
| `RAZORPAY_MODE` | `test` | Must be `test`; `RazorpayAdapter` blocks execution otherwise |
| `RAZORPAY_KEY_ID` | `None` | Razorpay Test Mode API Key ID |
| `RAZORPAY_KEY_SECRET` | `None` | Razorpay Test Mode API Key Secret |
| `RAZORPAY_WEBHOOK_SECRET` | `None` | Secret used by `WebhookVerifier` (`X-Razorpay-Signature`) |
| `LLM_PROVIDER` | `gemini` | Primary LLM provider (`gemini`, `groq`, or `huggingface`) |
| `GEMINI_API_KEY` | `None` | Google Gemini API key |
| `GEMINI_MODEL` | `gemini-3.6-flash` | Gemini model ID (via `os.getenv` in `GatewayConfig`) |
| `GROQ_API_KEY` | `None` | Optional Groq fallback API key |
| `GROQ_MODEL` | `llama-3.3-70b-versatile` | Groq model ID |
| `HF_TOKEN` | `None` | Optional Hugging Face fallback token |
| `HF_MODEL` | `meta-llama/Llama-3.3-70B-Instruct` | Hugging Face model ID |
| `DATABASE_URL` | `sqlite:///recoverai.db` | SQLite database path |
| `FRONTEND_API_KEY` | `test_frontend_key_default` | Lightweight client key for `X-API-Key` |
| `N8N_API_KEY` | `test_n8n_key_default` | Server-side secret required by `/mcp/execute` |
| `FRONTEND_CORS_ORIGIN` | `http://localhost:5173` | Allowed CORS origin for the Vite frontend |
| `N8N_BASE_URL` | `None` | Base webhook URL for n8n triggers (optional) |
| `HIGH_VALUE_THRESHOLD_INR` | `4000000` | Escalation threshold in minor units (`40000_00` = ₹40,000) |
| `RATE_LIMIT_CALLS` | `5` | Max requests per IP per rate-limit window |
| `RATE_LIMIT_PERIOD_SECONDS` | `60` | Rate-limit window duration in seconds |
| `ENABLE_CLOSED_LOOP_RECOVERY` | `True` | Auto-triggers `analyze_case` on `PAYMENT_FAILED` webhooks |
| `ENVIRONMENT` | `development` | `development`, `test`, or `production` |
| `LOG_LEVEL` | `INFO` | Logging level |

### Frontend (`frontend/.env`)

Copy `frontend/.env.example` to `frontend/.env`:

```ini
VITE_API_KEY=test_frontend_key_default
VITE_API_BASE_URL=
```

`VITE_API_KEY` must match `FRONTEND_API_KEY` in `.env`. Leave `VITE_API_BASE_URL` empty when using the Vite dev server, which proxies `/api/*` to `http://127.0.0.1:8000/*`.

---

## 4. Demo Database Preparation

To reset and populate `recoverai.db` with synthetic demo scenarios (note the required confirmation flag in `scripts/reset_demo_db.py`):

```powershell
uv run python scripts/reset_demo_db.py --development-demo-reset-confirm
uv run python scripts/seed_demo_data.py
```

> [!WARNING]
> `reset_demo_db.py` deletes all rows from all recovery tables in the configured `DATABASE_URL`. Do not run it against a database containing data you wish to keep.

---

## 5. Running the Application

### Manual Startup (Backend + Frontend)

Terminal 1 (Backend):
```powershell
uv run python -m uvicorn recoverai.api.main:app --reload --host 127.0.0.1 --port 8000
```

Terminal 2 (Frontend):
```powershell
cd frontend
npm run dev
```

Open `http://localhost:5173/` in your browser.

### Unified Startup Script (Includes n8n)

If Docker Desktop is running and you want to include n8n:
```powershell
.\scripts\start-all.ps1
.\scripts\check-health.ps1
```
To stop all services:
```powershell
.\scripts\stop-all.ps1
```

---

## 6. Basic Demonstration Workflow

1. **Open Console:** Navigate to `http://localhost:5173/` to view the Overview dashboard and seeded cases.
2. **Inspect Cases:** Open **Recovery Cases** (`/cases`) and click any case to inspect its Observed Evidence, Recovery Recommendation, Policy Decision, and Recovery Case Timeline.
3. **Trigger Analysis:** On an open case in `PLANNING` state, click **Analyze Case** (calls `POST /api/recovery-cases/{case_id}/analyze`, proxied to `POST /recovery-cases/{case_id}/analyze`).
4. **Human Approval:** High-value cases (> ₹40,000) or escalated actions appear in **Approvals** (`/approvals`), where an operator can approve (`POST /recovery-cases/{case_id}/actions/{action_id}/approve`) or abort (`POST /recovery-cases/{case_id}/abort`).
5. **Audit & Analytics:** View append-only audit records in **Audit** (`/audit`) and aggregated metrics in **Analytics** (`/analytics`).

---

## 7. Troubleshooting

- **`reset_demo_db.py` exits immediately:** Pass `--development-demo-reset-confirm` and ensure `ENVIRONMENT` is not `production`.
- **HTTP 401 / 403 from backend:** Verify `VITE_API_KEY` in `frontend/.env` matches `FRONTEND_API_KEY` in `.env`.
- **HTTP 429 Too Many Requests:** The in-memory `RateLimiter` allows `RATE_LIMIT_CALLS` (default `5`) calls per `60` seconds per IP on `/analyze`, `/approve`, `/abort`, and `/mcp/execute`.
- **Backend startup `EADDRINUSE`:** Port `8000` or `5173` is already in use; stop existing processes or run `.\scripts\stop-all.ps1`.
