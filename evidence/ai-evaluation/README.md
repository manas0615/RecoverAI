# AI Judgment Evaluation

## Current Status
RecoverAI's LLM integration uses `ConcreteLLMGateway` (`recoverai/llm_gateway/engine.py`), defaulting to `gemini-3.6-flash` (`GatewayConfig.gemini_model`), with optional Groq (`llama-3.3-70b-versatile`) and Hugging Face (`meta-llama/Llama-3.3-70B-Instruct`) fallbacks. Due to `429 Quota Exceeded` limits on the Free Tier under sustained load, it is not possible to run the 1,500-scenario benchmark against live Gemini.

## The Hybrid Smoke Test
To validate semantic integration without exceeding quota, `recoverai/evaluation/strategies.py` implements `HybridLiveGeminiStrategy`. It attempts live Gemini calls, validates JSON responses against Pydantic schemas, and falls back gracefully to deterministic rules (`deterministic_1.0`) when quota is exhausted or the provider fails.

## Planned Evaluation Protocol (Pending Quota)
With sufficient API quota, formal evaluation would:
1. Run a representative sub-sample of `ObservableCaseEvidence` scenarios.
2. Measure alignment between Gemini's proposed `ActionType` and the deterministic baseline.
3. Quantify unsafe AI proposals blocked by `PolicyEngine`.

*(Note: Prior fabricated quantitative AI metric claims have been removed from this repository in alignment with engineering honesty.)*
