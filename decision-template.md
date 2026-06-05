# Workflow Eligibility Decision Template

> A 5-minute pre-test that tells you whether a workflow is even worth A/B testing against self-hosted Llama.
> If it fails this template, skip the test — you'll waste cycles.

This is the same rubric we used at MirrorOps to evaluate 23 production workflows over 3 months. Llama kept 14. GPT kept 9. The eligibility template up-front saved us weeks of testing workflows that obviously belonged on one side.

---

## Step 1 — Classify the workflow

Answer in one sentence: **What does this workflow actually do with its input?**

Then pick the category that fits best:

| # | Category | Llama eligibility prior |
|---|---|---|
| A | **Input is the source of truth.** Extract / reformat / classify / translate / summarize. | ✅ Strong candidate |
| B | **Pattern matching on the input.** Sentiment, intent classification, entity extraction. | ✅ Strong candidate |
| C | **Multi-step reasoning beyond the input.** Strategic analysis, anomaly detection, creative work with constraints. | ❌ Likely stays on GPT/Claude |
| D | **Long context > 30k tokens with retrieval.** Mixed structured/unstructured input + question. | ❌ Likely stays on GPT/Claude (at Q4 quantization) |
| E | **Conversational with brand voice.** Multi-turn, empathy-sensitive, tone-critical. | ❌ Stays on GPT/Claude |
| F | **Security-relevant code review.** SQL injection patterns, auth bypass logic, etc. | ❌ Stays on Claude |

**If you picked C–F:** Stop. Don't waste a test cycle. The pattern is clear from 3 months of production data.

**If you picked A or B:** Continue to Step 2.

---

## Step 2 — Volume & cost check

- [ ] **Volume ≥ 100 calls/month?** Below this, switching savings don't cover even minimal infra overhead.
- [ ] **Current API spend on this workflow ≥ $5/month?** If the workflow is $0.50/month on GPT, switching is a rounding error.
- [ ] **Workflow is in production (not in development)?** Don't A/B-test workflows that aren't stable.

**If any of the three is "no":** Re-evaluate in 6 months. Don't test now.

---

## Step 3 — Evaluation feasibility

- [ ] **Can you define "correct output" in 1 sentence?** If you can't articulate it, you can't score it.
- [ ] **Do you have at least 20 real production inputs to test against?** Smaller samples produce noise.
- [ ] **Can you tolerate "different but acceptable" outputs?** Llama's outputs are stylistically different even when substantively correct. If your downstream consumer is brittle (regex parsing, exact-string-match), Llama may fail despite producing valid output.

**All three "yes":** You have a real A/B test. Proceed.

---

## Step 4 — Three-criteria scoring (after 2-week test window)

Score Llama against GPT on each criterion. Llama needs to **match or beat** on **all three** to win the slot.

### Quality

- 5: Indistinguishable from GPT in blind review
- 4: Slightly different style, equivalent substance
- 3: Different style, mostly equivalent substance, occasional minor miss
- 2: Misses regularly, requires human review every run
- 1: Wrong often enough that you can't trust it

**Pass threshold: ≥ 3 AND no worse than GPT by more than 1 point.**

### Latency

- 5: Faster than GPT (no network round-trip, local GPU)
- 4: Within 20% of GPT
- 3: 1.5–2× GPT
- 2: 2–3× GPT
- 1: > 3× GPT or unpredictable timing

**Pass threshold: ≥ 3.**

### Reliability

- 5: 100% completion over the test window, zero malformed outputs
- 4: 99%+ completion, < 1% malformed
- 3: 95%+ completion, structured-output recoverable with retry
- 2: 90%+ completion, frequent malformed outputs
- 1: < 90%

**Pass threshold: ≥ 4. Reliability is non-negotiable in production.**

---

## Step 5 — The decision

| Quality | Latency | Reliability | Decision |
|---|---|---|---|
| Pass | Pass | Pass | **Llama wins the slot.** Migrate. |
| Fail any | — | — | **GPT keeps the slot.** Document the failure mode in your eligibility log so you don't re-test the same class. |

---

## Documenting the result

Whatever the outcome, log it. Add a row to your eligibility log:

```
workflow_id: <slug>
category: A | B | C | D | E | F
test_window: <start> -> <end>
scores: { quality: X, latency: Y, reliability: Z }
decision: llama | gpt
note: <one sentence on what drove the decision>
```

Over time the log becomes your house-specific eligibility model. Better than any leaderboard.

---

## What this template is NOT

- ❌ Not a substitute for actually testing — Steps 4–5 require real production data.
- ❌ Not predictive at the model-size level. This is calibrated for Llama 3.3 70B at 4-bit quantization. If you run 405B or 8-bit, re-test eligibility.
- ❌ Not a one-time exercise. Re-run when models change (Llama 4 may shift categories C, D, E).

---

## Related

- **Full test framework on GitHub:** https://github.com/mirrorops-io/llama-vs-openai-framework (MIT licensed)
- **The video that drove the original 14/9 split:** https://youtube.com/@MirrorOps
- **Newsletter:** https://mirrorops.io

---

*Free download. No signup required. Built by MirrorOps for production AI operators.*
