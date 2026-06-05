# Example — Competitive Analysis Writeups

> **Result:** Llama lost this slot. GPT-4o keeps it. This is the canonical category-C failure.

## Workflow context

- **Volume:** ~20 analyses/month — triggered by sales prospect intake.
- **Category:** C (multi-step reasoning beyond the input).
- **Test window:** 3 weeks before pulling the plug.

## What the workflow does

1. Crawl the competitor's marketing site (cached HTML)
2. Identify their positioning (target market, pricing model, key claims)
3. Compare against the client's positioning (loaded from CRM)
4. Write a one-page strategic recommendation: "where the client should differentiate, what to avoid claiming, where to attack"

## Why this is category C

Look at the steps. Each one requires the model to **synthesize across the input**, not just extract from it:

- Step 1 → easy extraction (category A).
- Step 2 → still mostly extraction but with light interpretation (A→B border).
- Step 3 → **comparison**. Now reasoning is required.
- Step 4 → **recommendation**. Multi-step inference: read positioning → infer implication → connect to client's gaps → produce action items.

By step 4, Llama at Q4 is generic. GPT-4o stays specific.

## Sample output comparison (anonymized)

**Input setup:** Competitor is a mid-market n8n consulting firm in DACH. Client is an SMB-focused automation agency.

### GPT-4o recommendation snippet

> The competitor leads with "enterprise-grade n8n implementations" and prices project-based starting at €15k. They emphasize a 3-person delivery team and SOC2 readiness. The client's positioning around "automation for the SMB-end" is the right asymmetric play — do NOT match their enterprise messaging. Specifically:
>
> 1. Lean harder into "automation that pays back in 60 days" — competitor's enterprise positioning forces 6-month implementation cycles.
> 2. Avoid claiming SOC2 unless you actually pursue it. Their messaging is calibrated for buyers who need it; your buyers don't, so it's noise.
> 3. Their weakness is volume — 3 people can't scale below €5k engagements profitably. That's exactly your sweet spot.

**Reviewer assessment:** Specific. Each recommendation ties to a concrete competitor signal and a client-side action. This is what the sales team needs.

### Llama 3.3 70B Q4 recommendation snippet

> The competitor positions as an enterprise n8n consultancy with a focus on SOC2 compliance and project-based pricing. The client should differentiate by focusing on their SMB target market and faster delivery times. Key recommendations:
>
> 1. Emphasize SMB focus and rapid implementation.
> 2. Highlight cost-effective solutions compared to the competitor's enterprise pricing.
> 3. Avoid direct comparison on enterprise features like SOC2.

**Reviewer assessment:** Surface-level. The recommendations are technically correct but generic — they could apply to any SMB-vs-enterprise comparison. The strategic implications ("competitor can't scale below €5k profitably") aren't surfaced.

This is the failure mode: Llama identifies the surface positioning but doesn't push to step 4's "what does this mean for client action."

## Scoring

| Criterion | Llama Score | Note |
|---|---|---|
| Quality | 2 | Generic recommendations. Sales team rated them "not actionable." |
| Latency | 4 | Within range, but quality failure made latency irrelevant. |
| Reliability | 5 | Outputs were always well-formed, just substantively weak. |

**Decision:** GPT-4o keeps the slot.

## What we tried before pulling the plug

(See the full breakdown in the YouTube video — these are summarized.)

- **Chain-of-thought prompting:** Marginal improvement. Llama could be coaxed to write *more* but not to write *deeper*.
- **Multi-step prompting with intermediate critique:** Helped, but cost approached GPT-4o anyway.
- **Fine-tuning:** Would have required dozens of high-quality paired examples to even attempt. Not worth the maintenance overhead for ~20 runs/month.

## The lesson

**Multi-step reasoning at Q4 has a ceiling that prompt engineering can't break.** This is consistent with what we know about model size + quantization tradeoffs. The 70B at 4-bit is excellent for high-frequency input-driven tasks; it's not the frontier-model substitute for genuine strategic reasoning.

For workflows like this one, paying the GPT-4o API cost is the right answer — even when local infrastructure is free at the margin.

## Why this is documented here

Not because we expect you to migrate this workflow. We don't. **This example exists so you skip the test entirely** for similar workflows in your operation. Category C in the eligibility template catches them. Save your test cycles.
