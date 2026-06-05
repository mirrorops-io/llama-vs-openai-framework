# llama-vs-openai-framework

> Test framework, evaluation rubric, and side-by-side workflow examples from the MirrorOps production A/B test:
> **Llama 3.3 70B Q4 vs GPT-4o across 23 production workflows over 3 months.**

Companion repository to the YouTube video [I Replaced OpenAI With Self-Hosted Llama for 60 Percent of My Workflows. Where It Failed.](https://youtube.com/@MirrorOps) — covers the methodology you can apply to your own workflows.

## What's inside

```
configs/             Per-workflow config templates (GPT control vs Llama test)
  workflow_a.yaml      GPT-4o control config
  workflow_b.yaml      Llama 3.3 70B Q4 test config
evaluation/          The rubric we used
  rubric.md            3-criteria scoring (Quality / Latency / Reliability)
examples/            Real workflow comparisons (anonymized)
  email-summarization.md
  code-review.md
  competitive-analysis.md
decision-template.md   The pre-test eligibility checker (also free at mirrorops.io/llama-eligibility)
```

## TL;DR — the result

| | Outcome |
|---|---|
| Workflows tested | **23** |
| Llama kept the slot | **14 (60.9 %)** |
| OpenAI kept the slot | **9 (39.1 %)** |
| Test window | 3 months |
| Setup | Hetzner GEX44 (L40S 44 GB VRAM), Llama 3.3 70B at 4-bit quantization, A/B-routed in production |

## How to use this framework

1. **Read [`decision-template.md`](decision-template.md)** to check whether a workflow is even eligible for the test. Skip workflows that fail the eligibility check — testing them wastes cycles.
2. **Duplicate the workflow** using [`configs/workflow_a.yaml`](configs/workflow_a.yaml) (GPT control) and [`configs/workflow_b.yaml`](configs/workflow_b.yaml) (Llama test).
3. **Run both for at least two weeks** on the same real inputs. Sometimes longer for low-volume workflows.
4. **Score each run** with [`evaluation/rubric.md`](evaluation/rubric.md). Decision rule: Llama matches or beats on **all three** criteria → Llama keeps the slot. Else GPT keeps it.

## The 14 / 9 pattern

**Llama wins where input is the source of truth** (summarization, structuring, classification, translation, extraction).

**Llama fails where reasoning > input** (multi-step inference, strategic recommendations, anomaly detection, creative work with subtle constraints, long-context retrieval beyond 30k tokens at Q4).

See [`examples/`](examples/) for the specific cases that drove the split.

## What this framework is NOT

- ❌ **Not a benchmark.** No MMLU/HumanEval/HellaSwag here. These are production workflows with messy real inputs.
- ❌ **Not a recommendation that you should self-host.** If your AI spend is under $50/month, infrastructure overhead exceeds the savings. The test only pays off above a threshold.
- ❌ **Not the final answer.** Open weight models improve. Llama 4 may close more of the gap. Re-test in 12 months.

## License

MIT. See [LICENSE](LICENSE). Use it, fork it, improve it. PRs welcome if you have a workflow class we did not cover.

## Related

- **Decision template** (free, no signup): https://mirrorops.io/llama-eligibility
- **Newsletter** (cost-honest production AI playbook): https://mirrorops.io
- **YouTube channel**: https://youtube.com/@MirrorOps

---

**Built by MirrorOps.** Production AI agents you actually own. No hype, no slop.
