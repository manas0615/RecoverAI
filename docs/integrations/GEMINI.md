# Gemini & LLM Gateway Integration

RecoverAI's intelligence layer (`recoverai/intelligence/` and `recoverai/llm_gateway/`) uses a provider-agnostic gateway with strict JSON schema validation and deterministic fallback.

---

## 1. Configuration (`GatewayConfig` in `recoverai/llm_gateway/config.py`)

| Environment Variable | Default | Purpose |
|:---|:---|:---|
| `LLM_PROVIDER` | `gemini` | Primary provider (`gemini`, `groq`, `huggingface`) |
| `GEMINI_API_KEY` | `None` | Google Gemini API key (`x-goog-api-key` header) |
| `GEMINI_MODEL` | `gemini-3.6-flash` | Gemini model passed to `v1beta/models/{model}:generateContent` |
| `GROQ_API_KEY` | `None` | Optional Groq fallback key |
| `GROQ_MODEL` | `llama-3.3-70b-versatile` | Groq model ID |
| `HF_TOKEN` | `None` | Optional Hugging Face fallback token |
| `HF_MODEL` | `meta-llama/Llama-3.3-70B-Instruct` | Hugging Face model ID |

---

## 2. Evidence Bundle & Structured Output
`ConcreteLLMGateway._build_evidence_bundle()` constructs a typed `RecoveryEvidenceBundle` containing `case_id`, `revenue_source`, `amount_formatted`, `customer_id`, `customer_failure_count`, `has_systemic_signal`, `observed_events` (`ObservedEventFact`), and `prior_recovery_actions`.

Two LLM calls are made per analysis:
1. **`synthesize_cause`**: Returns `CauseAssessmentModel` (`category`, `confidence`, `confidence_meaning`, `reasoning`, `evidence_references`).
2. **`generate_intervention_candidates`**: Returns `InterventionPlanResponseModel` (`candidates` list with `action_type`, `confidence`, `reasoning`, `evidence_references`).

Prompts explicitly forbid financial calculations and generic boilerplate, and `RevenueIntelligenceAnalyzer` strips any `evidence_references` whose `source_id` is not in the actual case `events`. Expected recovery value (`amount_minor * probability`) is always computed deterministically in Python.

---

## 3. Fallback & Limitations
- **Provider Fallback:** `ConcreteLLMGateway` iterates through `[primary] + remaining_providers`. `ConfigurationError` (missing key / HTTP 401/403), `ProviderError` (HTTP 429/500/network), `json.JSONDecodeError`, and `ValidationError` trigger fallback to the next provider.
- **Deterministic Fallback:** If all providers fail (`GatewayError`), `RevenueIntelligenceAnalyzer` falls back to `_deterministic_cause_assessment()` and `_deterministic_intervention_plan()` (`selection_model_version="deterministic_1.0"`).
- **Evaluation Limitation:** Free Tier `429 Quota Exceeded` limits prevent running the 1,500-case benchmark against live Gemini; scale benchmarks use `llm_gateway=None`.
