# Evaluation Methodology

> [!NOTE]
> See [Testing & Evaluation](TESTING_AND_EVALUATION.md) for full details including automated test suites and CI.

RecoverAI separates the evaluation of its deterministic system architecture from live AI reasoning and provider integration.

## 1. Frozen 1,500-Case Benchmark (Seed 42)
- **Artifact:** [benchmark_1500_seed42.md](reports/benchmark_1500_seed42.md)
- **Configuration:** Runs with `llm_gateway=None` (`deterministic_1.0`) and an isolated synthetic oracle across 1,500 generated scenarios (`₹6,060,636.74` simulated amount at risk).
- **Results:**
  - **L0 (No Intervention):** 8.2% recovery rate, ₹569,697.22 simulated gross recovery, 0 violations.
  - **L1 (Naive Retry):** 54.5% recovery rate, ₹3,232,371.94 simulated gross recovery, **519 policy violations, 218 stopping violations (FAIL)**.
  - **L2 (Safe Deterministic):** 32.0% recovery rate, ₹1,825,326.26 simulated gross recovery, 0 violations.
  - **L3 (RecoverAI Bounded):** **47.5%** recovery rate, **₹2,709,921.81** simulated gross recovery (+48.5% vs L2), **0 policy violations (PASS)**.

## 2. Live Gemini Evaluation
Uses `ConcreteLLMGateway` (`gemini-3.6-flash` default) via `HybridLiveGeminiStrategy` to validate prompt formatting, JSON schema parsing, and deterministic fallback. Free Tier `429 Quota Exceeded` limits preclude running 1,500 live queries.

## 3. Adversarial & Red-Team Validation
Documented in [evidence/adversarial/README.md](../evidence/adversarial/README.md).

## 4. Real Razorpay Test Mode Evidence
Manual Test Mode cases A001–A005 are archived in [evidence/razorpay/README.md](../evidence/razorpay/README.md).
