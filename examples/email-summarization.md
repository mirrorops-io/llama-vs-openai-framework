# Example — Email Summarization

> **Result:** Llama won this slot. Migrated 2026-Q1. Still running on Llama.

## Workflow context

- **Volume:** ~200 customer emails/day → structured CRM entries.
- **Category:** A (input is the source of truth — extract + reformat).
- **Test window:** 2 weeks paired, then 1 month shadow before flipping primary.

## Inputs

Real production customer emails. Examples (anonymized):

```
Subject: Frage zur Rechnung 2025-1142
Hi, ich habe die Rechnung 2025-1142 bekommen aber kann den Posten
"Setup-Fee" nicht zuordnen. Können Sie das aufschlüsseln? Termin nächste
Woche Dienstag wäre gut.
LG, M. Schäfer
```

## Outputs (paired)

### GPT-4o output

```json
{
  "sender": "M. Schäfer",
  "intent": "question",
  "action_items": [
    "Setup-Fee auf Rechnung 2025-1142 aufschlüsseln",
    "Termin nächste Woche Dienstag bestätigen"
  ],
  "urgency": "medium",
  "summary": "Frage zur Rechnung 2025-1142 (Setup-Fee unklar) + Terminwunsch Dienstag."
}
```

### Llama 3.3 70B Q4 output

```json
{
  "sender": "M. Schäfer",
  "intent": "question",
  "action_items": [
    "Setup-Fee der Rechnung 2025-1142 erklären",
    "Termin am nächsten Dienstag bestätigen"
  ],
  "urgency": "medium",
  "summary": "Kunde fragt nach Aufschlüsselung des Setup-Fee auf Rechnung 2025-1142 und schlägt Termin am Dienstag vor."
}
```

**Reviewer note:** Substance identical. Llama is slightly more verbose in the summary field. Action items phrased differently but semantically equivalent. Downstream CRM consumer doesn't care about the phrasing.

## Scoring

| Criterion | Llama Score | Note |
|---|---|---|
| Quality | 4 | Slightly more verbose, same substance. |
| Latency | 5 | 1.8s vs 2.4s GPT-4o-mini (local GPU, no round-trip). |
| Reliability | 5 | 100% valid JSON over 14 days = 2,800 runs. Zero malformed. |

**Decision:** Llama wins the slot.

## Why this worked

- **Single-pass task:** Extract → reformat. No reasoning beyond the input.
- **Fixed schema:** JSON structure constrained, easy for both models.
- **Tolerant downstream:** CRM accepts equivalent phrasing.
- **High volume:** ~6,000 runs/month makes the cost differential real.

## Where this would have failed

If the workflow had required:
- **Sentiment-with-context** (e.g., "is this customer escalating based on their previous 3 tickets?") → category C, multi-step reasoning, Llama would have struggled
- **Anomaly detection** (e.g., "is this email a billing fraud attempt?") → category C
- **Brand-voice reply drafting** → category E, GPT-only territory

The eligibility check in [`../decision-template.md`](../decision-template.md) catches these before you waste a test cycle.
