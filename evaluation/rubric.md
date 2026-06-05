# Evaluation Rubric

The same 3-criteria rubric used to drive the 14/9 split in the MirrorOps test.
Llama wins the slot if it **matches or beats** GPT on **all three** criteria.
Else GPT keeps the slot.

> Why three criteria, not five? Three is the most you can hold in your head
> while scoring 50+ outputs. Five becomes process-theater. Three is enough
> to discriminate the cases that matter.

---

## Criterion 1 — Quality

Did the output do the job correctly?

| Score | Meaning |
|-------|---------|
| 5 | **Indistinguishable from GPT in blind review.** A second reviewer can't tell which model produced the output. |
| 4 | **Slightly different style, equivalent substance.** Verbosity, sentence rhythm, or phrasing differs, but the substance is identical. Downstream consumers see no difference. |
| 3 | **Mostly equivalent, occasional minor miss.** ~5–10% of outputs need light human cleanup or a retry. Acceptable for high-volume workflows. |
| 2 | **Misses regularly.** Every run needs human review. Not viable in production at scale. |
| 1 | **Wrong often enough that you can't trust it.** Don't ship. |

**Pass threshold:** ≥ 3 AND no worse than GPT by more than 1 point.

**How to score in practice:** Sample 20–50 paired outputs (same input, both models). Score blind — don't look at which model produced which output. Use a second reviewer if you have one. Aggregate.

---

## Criterion 2 — Latency

Time from request to complete response.

| Score | Meaning |
|-------|---------|
| 5 | **Faster than GPT.** No network round-trip, local GPU. Common for short outputs. |
| 4 | **Within 20% of GPT.** Often the case for medium outputs at Q4 on a single L40S. |
| 3 | **1.5× to 2× GPT.** Llama at Q4 on long-context inputs typically lands here. |
| 2 | **2× to 3× GPT.** Acceptable only if the workflow is async / non-blocking. |
| 1 | **> 3× GPT or unpredictable timing.** Don't ship for synchronous workflows. |

**Pass threshold:** ≥ 3.

**How to score in practice:** Log inference duration for each call. Compare p50 and p95. If p95 is wildly worse than p50, investigate — usually the model is loading or context-shifting.

---

## Criterion 3 — Reliability

Does the workflow complete without errors over the test window?

| Score | Meaning |
|-------|---------|
| 5 | **100% completion** over the test window, **zero malformed outputs**. Production-ready. |
| 4 | **99%+ completion**, < 1% malformed. Recoverable with single retry. |
| 3 | **95%+ completion**, structured-output recoverable with retry-on-malformed logic. Acceptable. |
| 2 | **90%+ completion**, frequent malformed outputs. Friction every day. |
| 1 | **< 90%**. Operations cost exceeds savings. |

**Pass threshold:** ≥ 4. **Reliability is non-negotiable in production.** Quality and latency you can trade off. Reliability you can't.

**How to score in practice:** Count completed-vs-attempted over the entire test window (not just sampled runs). Distinguish:
- **Failed completion** (timeout, exception)
- **Completed but malformed** (JSON didn't parse, schema invalid)
- **Completed and clean**

Score on the first two combined.

---

## Decision matrix

| Quality | Latency | Reliability | Decision | Note |
|---------|---------|-------------|----------|------|
| Pass | Pass | Pass | **Llama wins the slot.** | Migrate. |
| Pass | Pass | Fail | GPT keeps the slot. | Investigate retry logic; sometimes a retry layer flips reliability. |
| Pass | Fail | Pass | GPT keeps the slot. | Llama latency rarely improves at the same quantization. Try 8-bit only if cost math works. |
| Fail | * | * | GPT keeps the slot. | Quality doesn't recover with infrastructure changes. |

---

## After the decision

**If Llama won:** Document the workflow class in your eligibility log. Re-test in 12 months when models change.

**If GPT won:** Document the **specific failure mode** in your eligibility log. This is your house-specific knowledge — over time it becomes more useful than any leaderboard. Don't re-test the same class until model architecture meaningfully changes (e.g., Llama 4 release).

---

## Anti-patterns to avoid

- **Don't tune the prompt asymmetrically.** If you change the prompt for one side, you've invalidated the test. Re-run both.
- **Don't compare against synthetic benchmarks.** This rubric is for **your** workflows on **your** real inputs. Don't substitute MMLU scores or HumanEval results.
- **Don't ship on a 50-sample test.** Below 100 paired runs, you're in noise territory. Either run longer or accept the result is preliminary.
- **Don't fall in love with the savings.** Llama feels free because the marginal cost is $0. The infrastructure cost is real. Run the cost math for your actual volume before declaring victory.

---

*Part of the [llama-vs-openai-framework](../README.md).*
