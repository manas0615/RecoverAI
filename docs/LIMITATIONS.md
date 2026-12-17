# Known Limitations & Prototype Boundaries

RecoverAI is an engineering prototype. The following limitations and findings were verified directly against the current repository state:

---

## 1. Provider & Execution Scope
- **Razorpay Test Mode Only:** `RazorpayAdapter.execute_payment_link()` rejects any execution where `RAZORPAY_MODE != "test"`.
- **Single Implemented Action Adapter:** While `PolicyEngine` allows `WAIT`, `CREATE_PAYMENT_LINK`, `SEND_PAYMENT_LINK_NOTIFICATION`, `PAYMENT_LINK_REMINDER`, `SUPPRESS`, and `ESCALATE`, `RazorpayAdapter` only implements `CREATE_PAYMENT_LINK`.
- **No Production Payment Settlement:** All Razorpay evidence (A001–A005) and demo cases operate in Test Mode.

## 2. Infrastructure & Persistence
- **Single-Node SQLite:** Uses a local SQLite file (`recoverai.db`) with WAL mode, which is suitable for local development and single-process execution rather than multi-node horizontal scaling.
- **In-Memory Rate Limiter:** `RateLimiter` in `recoverai/api/main.py` stores timestamps in a Python dictionary keyed by `request.client.host`. It resets on process restart and does not inspect `X-Forwarded-For`.
- **Lightweight Frontend Credential:** `VITE_API_KEY` (`test_frontend_key_default`) is bundled in client JavaScript and is observable in browser network/source inspection.

## 3. AI Evaluation & Quota Constraints
- **Free Tier Quota Limits:** Large-scale live Gemini evaluation is blocked by `429 Quota Exceeded` limits; the 1,500-scenario benchmark runs with `llm_gateway=None` (`deterministic_1.0`).
- **No Causal AI Uplift Claim:** Existing benchmarks validate deterministic `PolicyEngine` bounds and closed-loop orchestration, not live LLM recovery uplift.

## 4. Observed Test Suite Drift (Current Local Checkout)
Running the test suites on the current local checkout without code modifications revealed:
- **Backend (`tests/unit` + `tests/integration`):** 236 passed, **8 failed** when run together in a single `pytest` process (`test_q_provider_429_transient_failure`, `test_concurrent_execution`, `test_network_unknown`, `test_golden_path`, `test_high_value_escalates_and_does_not_execute`, `test_below_threshold_approves_and_executes`, `test_resume_approved_human_callback`, `test_create_payment_link_execution_path`). Spot-checks in isolation (`test_golden_path.py`, `test_high_value_policy.py`, `test_concurrent_execution.py`, `test_human_approval.py`) pass, indicating shared `AppContainer` mock leakage across tests in the same process rather than environment or source-diff breakage.
- **Frontend (`npx vitest run`):** 9 passed, **6 failed**. `CoreJourney.test.tsx` fails because its `vi.mock("../hooks/useApi")` does not export `useAnalytics` (added to `Dashboard.tsx`), and `FixtureStates.test.tsx` fails because `CaseDetailView` renders React Router `<Link>` components without a `<MemoryRouter>` wrapper in the test.
- **CI Coverage:** `.github/workflows/ci.yml` runs Ruff, Mypy, and Pytest, but does not run frontend Vitest or Oxlint checks.
