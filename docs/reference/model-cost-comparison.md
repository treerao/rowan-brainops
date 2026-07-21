# OpenAI Model Cost & Properties Comparison

_Last updated: 2026-07-21_

Reference for selecting cost-effective OpenAI models for OpenClaw agent tasks.

## Current Rowan config (as of 2026-07-21)

| Role | Model | $/M in | $/M out |
|---|---|---|---|
| Primary | `openai/gpt-5.6-luna` | $1.00 | $6.00 |
| Fallback 1 | `openai/gpt-5.6-terra` | $2.50 | $15.00 |
| Fallback 2 | `anthropic/claude-sonnet-5` | — | — |

The chain escalates in capability *and* cost on failure, and fallback 2 is
deliberately a different provider so an OpenAI-wide outage does not take out
every fallback at once. Rationale in
[`../journal/ops-journal.md`](../journal/ops-journal.md).

> **Alias trap:** the bare `gpt-5.6` alias routes to **Sol**, the $5/$30
> flagship — 5x Luna. Always name the variant explicitly.

## GPT-5.6 Family (GA 2026-07-09)

| Model | Input $/M | Output $/M | Context | Est. Monthly Cost* | Best For |
|---|---|---|---|---|---|
| GPT-5.6 Luna | $1.00 | $6.00 | — | ~$22 | Fastest, cheapest; latency-sensitive and high-volume work where Sol-grade reasoning is overkill |
| GPT-5.6 Terra | $2.50 | $15.00 | 1M | ~$55 | Balanced everyday workhorse; ~GPT-5.5 performance at half Sol's cost |
| GPT-5.6 Sol | $5.00 | $30.00 | — | ~$110 | Flagship; deepest reasoning, highest price |

Cached input bills at 10% of standard rates; the Batch API halves everything.
OpenAI has not published a separate long-context input tier for 5.6.

## Model Comparison (older families, prices as of 2026-03-13)

| Model | Input $/M tokens | Output $/M tokens | Context Window | Est. Monthly Cost* | Best For |
|---|---|---|---|---|---|
| GPT-5 nano | $0.05 | $0.40 | 200K | ~$1.30 | Cheapest option; summarization, classification, simple tasks |
| GPT-4.1 nano | $0.10 | $0.40 | 1M | ~$1.80 | Best context-per-dollar; large system prompts |
| GPT-4o mini | $0.15 | $0.60 | 128K | ~$2.70 | Legacy budget model; broad community support |
| GPT-5 mini | $0.25 | $2.00 | 200K+ | ~$4.50 | Mid-tier 5-series reasoning at low cost |
| GPT-4.1 mini | $0.40 | $1.60 | 1M | ~$7.20 | Strongest tool calling of budget models; 1M context |
| GPT-5 | $1.25 | $10.00 | 200K+ | ~$32.50 | Full 5-series baseline |
| GPT-5.2 | $1.75 | $14.00 | 200K+ | ~$45.50 | Frontier reasoning; complex multi-step tasks |
| GPT-5.2 Pro | — | — | — | Higher | Extended reasoning tier |
| GPT-5.4 | ~$2+ | ~$14+ | — | — | Latest frontier (March 2026); pro tier $30/$180 |

\* _Estimated monthly cost based on 10M input + 2M output tokens._

## Key Observations

- **GPT-5 nano** is ~67% cheaper than GPT-4o mini and outperforms it on most benchmarks with a larger context window (200K vs 128K).
- **GPT-4.1 nano** and **GPT-4.1 mini** both offer 1M token context, which matters for OpenClaw where the system prompt alone is ~17K tokens and agent context can exceed 64K.
- **GPT-4.1 mini** has the best tool/function calling reliability among budget models, beating GPT-4o in many benchmarks at 83% lower cost.
- **GPT-5.2** is ~35x more expensive than GPT-5 nano — reserve for tasks requiring deep reasoning.
- **GPT-5 mini** at $0.25/$2.00 is a practical daily driver: most of the 5-series reasoning capability at ~10% of GPT-5.2's cost.
- All models support the **Batch API** for 50% savings on async workloads.

## OpenClaw-Specific Notes

- OpenClaw's system prompt is ~17K tokens; 32K context minimum, 64K+ recommended for production with sub-agents.
- No native task-based model routing exists in OpenClaw — model switching is manual via `/model <alias>` in chat.
- Current config: see [Current Rowan config](#current-rowan-config-as-of-2026-07-21) above. Check with `openclaw models status` rather than trusting this file.
- Fallback chains should span providers. `openclaw security audit` flags same-provider-only chains as `models.weak_tier`.

## Recommended Strategy

1. **Daily driver**: GPT-5.6 Luna — current primary.
2. **Harder reasoning**: escalate to GPT-5.6 Terra (`/model gpt-5.6-terra`), which is also fallback 1.
3. **Hardest**: GPT-5.6 Sol, at 5x Luna. Deliberate opt-in only.

## Sources

- [OpenAI API Pricing](https://openai.com/api/pricing/)
- [GPT-5.6 Terra — OpenRouter](https://openrouter.ai/openai/gpt-5.6-terra) (5.6 pricing, 2026-07)
- [GPT-5.6 pricing: Sol, Terra, Luna — eesel AI](https://www.eesel.ai/blog/gpt-5-6-pricing) (5.6 tier positioning, 2026-07)
- [GPT-4.1 mini - Artificial Analysis](https://artificialanalysis.ai/models/gpt-4-1-mini)
- [GPT-5 Nano vs GPT-4o mini Comparison (Appaca)](https://www.appaca.ai/resources/llm-comparison/gpt-5-nano-vs-gpt-4o-mini)
- [GPT-5 Nano vs GPT-4.1 Mini Comparison (Appaca)](https://www.appaca.ai/resources/llm-comparison/gpt-5-nano-vs-gpt-4-1-mini)
- [GPT-4o mini vs GPT-5 nano Benchmarks (llm-stats.com)](https://llm-stats.com/models/compare/gpt-4o-mini-2024-07-18-vs-gpt-5-nano-2025-08-07)
- [GPT-5 Nano Pricing Guide (gptbreeze.io)](https://gptbreeze.io/blog/gpt-5-nano-pricing-guide/)
- [OpenAI API Pricing 2026 - All Models (pricepertoken.com)](https://pricepertoken.com/pricing-page/provider/openai)
- [GPT-5 API Pricing 2026 (pricepertoken.com)](https://pricepertoken.com/pricing-page/model/openai-gpt-5)
- [Cheapest Models for OpenClaw (haimaker.ai)](https://haimaker.ai/blog/cheapest-models-openclaws/)
- [Best Local LLMs for OpenClaw Agents (clawctl.com)](https://www.clawctl.com/blog/best-local-llm-coding-2026)
- [OpenClaw Gateway Configuration](https://docs.openclaw.ai/gateway/configuration)
