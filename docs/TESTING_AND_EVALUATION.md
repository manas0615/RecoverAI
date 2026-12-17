# Testing & Evaluation

RecoverAI strictly separates **engineering verification** (unit, integration, and frontend tests), **synthetic scale simulation** (the 1,500-case benchmark), **live Test Mode evidence** (Razorpay cases A001–A005), and **AI evaluation**.

---

## 1. Automated Test Suites

### Backend (`tests/`)
- `tests/unit/`: Unit tests for API routes (`test_api.py`, `test_api_analyze.py`, `test_rate_limit.py`), application services (`test_closed_loop.py`, `test_action_service_n8n.py`), domain entities, evaluation separation, Razorpay ingestion/integration, intelligence/LLM gateway, MCP tools, persistence, `PolicyEngine`, `RecoveryStateMachine`, and `VerificationEngine`.
- `tests/integration/`: Integration tests covering adversarial safety, concurrent execution, duplicate webhooks, failure matrix, golden path, high-value policy, human approval, invalid HMAC, provider isolation, recovery loop, and systemic degradation.
- `tests/e2e/test_real_testmode.py`: Explicit live Razorpay Test Mode E2E test (requires `ALLOW_REAL_RAZORPAY=1` and Test Mode credentials).

**Running locally (excluding live-provider E2E):**
```powershell
uv run python -m pytest tests/unit tests/integration --tb=short -q
```
*Observed local baseline on current checkout:* **236 passed, 8 failed** (244 tests collected in `tests/unit` + `tests/integration`). The 8 integration failures occur when `tests/unit` and `tests/integration` run together in one process due to shared `AppContainer` mock leakage; running those integration tests in isolation passes (see [Limitations](LIMITATIONS.md)).

### Frontend (`frontend/src/__tests__/`)
**Running locally:**
```powershell
cd frontend
npx vitest run
```
*Observed local baseline on current checkout:* **9 passed, 6 failed** across 7 test files (15 tests total). `MoneyValue`, `UnavailableMetric`, `StatusBadge`, `ErrorState`, and `Timeline` pass; `CoreJourney.test.tsx` (1 test) and `FixtureStates.test.tsx` (5 tests) fail due to test mock/router setup drift.

### CI Pipeline (`.github/workflows/ci.yml`)
Runs on `windows-latest` on push/PR to `main`:
1. `uv run ruff format --check .`
2. `uv run ruff check .`
3. `uv run mypy recoverai/ tests/`
4. `uv run pytest tests/`

*(Note: Frontend Vitest/Oxlint checks are not currently part of `.github/workflows/ci.yml`.)*

---

## 2. Synthetic Benchmark (Seed 42, 1,500 Scenarios)

- **Artifact:** [benchmark_1500_seed42.md](reports/benchmark_1500_seed42.md)
- **Methodology:** Deterministic synthetic scenario generator (`Seed=42`, `1,500` cases, total simulated amount at risk `₹6,060,636.74`) running with `llm_gateway=None` (deterministic fallback) and an isolated oracle. **No real Razorpay API or live Gemini calls are made.**

| Strategy | Description | Simulated Recovery Rate | Simulated Gross Recovery | Policy Violations | Stopping Violations |
|:---|:---|---:|---:|---:|---:|
| **L0** | No Intervention | 8.2% | ₹569,697.22 | 0 | 0 |
| **L1** | Naive (Retry Everything) | 54.5% | ₹3,232,371.94 | **519** | **218** |
| **L2** | Safe Deterministic | 32.0% | ₹1,825,326.26 | 0 | 0 |
| **L3** | **RecoverAI (Bounded)** | **47.5%** | **₹2,709,921.81** | **0** | **0** |

> [!NOTE]
> Simulated gross recovery is **not** real recovered revenue, and this benchmark does **not** prove live Gemini superiority over deterministic rules.

---

## 3. Live Razorpay Test Mode & AI Evaluation

- **Razorpay Test Mode (A001–A005):** Documented in [evidence/razorpay/README.md](../evidence/razorpay/README.md). Includes verified recoveries (A001, A002, A004) as well as real defects uncovered during Test Mode runs (A003 closed-loop correlation defect, A005 historical threshold wiring gap).
- **AI Evaluation:** Documented in [evidence/ai-evaluation/README.md](../evidence/ai-evaluation/README.md). Live 1,500-case Gemini evaluation is constrained by Free Tier `429 Quota Exceeded` limits; `HybridLiveGeminiStrategy` validates prompt formatting, JSON schema parsing, and deterministic fallback.
