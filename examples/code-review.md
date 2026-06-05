# Example — Code Review for n8n Custom Code Nodes

> **Result:** Llama won this slot, with a caveat (see below). Migrated 2026-Q1.

## Workflow context

- **Volume:** ~80 reviews/month — every n8n workflow change triggers a code review on Custom Code nodes.
- **Category:** A/B blend. Mostly pattern matching on the input snippet, occasionally requires reasoning about wider workflow context.
- **Test window:** 4 weeks (longer than minimum because volume is moderate).

## Inputs

Real JavaScript snippets from n8n Custom Code nodes:

```javascript
// items is the array from the previous node
const grouped = {};
for (const item of items) {
  const key = item.json.customer_id;
  if (!grouped[key]) grouped[key] = [];
  grouped[key].push(item.json);
}
return [{ json: grouped }];
```

## Prompt (identical both sides)

```
You are a code reviewer for n8n Custom Code nodes (JavaScript).
Review the snippet and flag:
1. Bugs (with line reference)
2. Style issues (with line reference)
3. Performance issues (with line reference)

Output JSON:
{
  "bugs": [{ "line": int, "issue": string, "severity": "low|medium|high" }],
  "style": [{ "line": int, "issue": string }],
  "performance": [{ "line": int, "issue": string }]
}
```

## Outputs (paired)

### GPT-4o output

```json
{
  "bugs": [
    {
      "line": 5,
      "issue": "items array could contain entries without json.customer_id, leading to undefined key.",
      "severity": "medium"
    }
  ],
  "style": [
    { "line": 3, "issue": "const + for...of is idiomatic; prefer Object.create(null) for grouped to avoid prototype pollution." }
  ],
  "performance": []
}
```

### Llama 3.3 70B Q4 output

```json
{
  "bugs": [
    {
      "line": 5,
      "issue": "If item.json.customer_id is undefined, all such items get grouped under the key 'undefined'.",
      "severity": "medium"
    }
  ],
  "style": [
    { "line": 4, "issue": "Could use Object.fromEntries with a groupBy helper for cleaner code." }
  ],
  "performance": []
}
```

**Reviewer note:** Both caught the same bug. Both surfaced style suggestions (different ones, both valid). Performance section empty for both — correct for this snippet.

## Scoring

| Criterion | Llama Score | Note |
|---|---|---|
| Quality | 4 | Caught same bugs, ±1 false negative in 20 samples. |
| Latency | 4 | 3.2s vs 2.8s GPT-4o. Acceptable. |
| Reliability | 5 | 100% valid JSON over 80 reviews/month × 4 weeks = ~74 runs. Zero malformed. |

**Decision:** Llama wins the slot.

## ⚠️ The caveat

For **unfamiliar code patterns** — code that uses an API or library style I don't write myself — I still route to Claude. Llama 3.3 70B is conservative in its critique and tends to under-flag issues in code patterns it has weaker exposure to.

In practice this means: most n8n Custom Code reviews go to Llama. The occasional review of (e.g.) Deno-specific async patterns or unusual TypeScript decorator usage gets routed to Claude.

We added a 1-line classifier upstream that detects "exotic" patterns and routes accordingly. The marginal cost is negligible because exotic patterns are < 5% of total volume.

## Why this worked

- **Well-known language (JavaScript) + well-known runtime (n8n).** Llama has strong exposure.
- **Fixed output schema.** JSON discipline holds up at Q4.
- **Tolerant downstream.** A human reads the review before action — false negatives caught at review time.

## Where this would have failed

- **Security-relevant code review** (SQL injection, auth bypass) → see the failure mode in the YouTube video. Claude wins this class.
- **Cross-file refactoring suggestions** → multi-step reasoning, Llama drops accuracy.
- **Performance review on hot paths with profiling data** → Llama struggles to reason about latency budgets.
