# RecoverAI Demo Runbook

> [!NOTE]
> See [Getting Started](GETTING_STARTED.md) for the full environment variable reference and troubleshooting guide.

## Prerequisites
- **Python 3.11+** (managed via `uv`)
- **Node.js 18+**
- **Razorpay Test Mode Credentials** (`RAZORPAY_MODE=test`)
- **Gemini API Key** (optional; falls back to `deterministic_1.0` if omitted or rate-limited)

```powershell
.\scripts\setup.ps1
Copy-Item frontend\.env.example frontend\.env
```

## Running the Services

**1. Start the Backend API**
```powershell
uv run python -m uvicorn recoverai.api.main:app --reload --host 127.0.0.1 --port 8000
```

**2. Start the Frontend Console**
```powershell
cd frontend
npm install
npm run dev
```

**3. Seed the Database**
```powershell
uv run python scripts/reset_demo_db.py --development-demo-reset-confirm
uv run python scripts/seed_demo_data.py
```

## Demonstration Steps
1. Open `http://localhost:5173/` in your browser.
2. Open **Recovery Cases** (`/cases`) to inspect the seeded scenarios.
3. To ingest a webhook locally, send a signed `payment.failed` payload to `POST http://127.0.0.1:8000/webhooks/razorpay/{merchant_id}` with a valid `X-Razorpay-Signature` HMAC-SHA256 header.
4. Open a `PLANNING` case and click **Analyze Case** to run `RevenueIntelligenceAnalyzer` and `PolicyEngine`.
5. High-value cases (`> ₹40,000`) appear in **Approvals** (`/approvals`) for operator approval (`POST /recovery-cases/{case_id}/actions/{action_id}/approve`).

> [!WARNING]
> Never use production Razorpay credentials. Always enforce `RAZORPAY_MODE=test`.
