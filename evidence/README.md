# Evidence Root

This directory contains the evidence artifacts, benchmark references, and engineering validation summaries for RecoverAI.

RecoverAI separates different classes of evidence to avoid blending architectural capabilities with live API constraints:

| Evidence Class | What It Supports | Primary Artifact |
|:---|:---|:---|
| **Synthetic Benchmark** | Structural efficacy and safety of `PolicyEngine` and closed-loop orchestration across 1,500 deterministic scenarios (`llm_gateway=None`, Seed 42). Does **not** measure live AI quality or real revenue. | [benchmark_1500_seed42.md](../docs/reports/benchmark_1500_seed42.md) |
| **AI Evaluation** | Structural integration with `ConcreteLLMGateway` (`gemini-3.6-flash` default), JSON schema validation, and deterministic fallback (`deterministic_1.0`). Live 1,500-case evaluation is blocked by Free Tier `429` quota limits. | [ai-evaluation/README.md](ai-evaluation/README.md) |
| **Adversarial QA** | Offline red-team findings documenting two patched defects (closed-loop correlation tag and missing-amount verification bypass) and verified boundary controls. | [adversarial/README.md](adversarial/README.md) |
| **Razorpay Test Mode** | Live Test Mode executions (A001–A005) proving Payment Link creation, webhook verification, and historical defect discovery/resolution. | [razorpay/README.md](razorpay/README.md) |
