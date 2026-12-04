# Pixi: AI-Assisted Fulfilment Reconciliation

**Case study by Olayinka Bello**

A worked proposal for replacing Pixi's manual weekly fulfilment reconciliation with an AI-assisted pipeline. It is designed to cut human review time from about 4 hours to about 1 hour a week, while keeping every decision traceable and under human control.

## Live demo

**[View the interactive brief](https://olayinka08.github.io/pixi-fulfilment-case-study/)**

## Contents

| File | Description |
|---|---|
| `index.html` | Two-page interactive visual brief: workflow, architecture, AI judgement framework, business outcomes and pilot plan |
| `worked-example.html` | Synthetic worked example: four reconciliation scenarios with source data, the reconciliation output table and scenario detail cards |
| `demo.html` | Interactive demo of the AI exception explanation step, including the escalation path |
| `demo.py` | Runnable Python script for the same AI step |
| `pixi-reconciliation-brief.pdf` | Two-page PDF version of the brief |

## Running the Python demo

```bash
# No API key needed: uses a mock response
python demo.py --mock

# Trigger the escalation path (low-confidence scenario)
python demo.py --mock --scenario escalation

# Live mode (requires an OpenAI API key)
pip install openai
export OPENAI_API_KEY="your-key-here"
python demo.py --scenario normal
```

## Architecture summary

```
Shopify Fulfilment API
Warehouse Dispatch CSV      ->  Bronze (raw)  ->  Silver (match)  ->  AI triage  ->  Human review  ->  NetSuite export
Warehouse Email (IMAP)
```

Key design decisions:
- Deterministic rules handle clean matches, so AI is never called for clear cases
- An LLM API (GPT-4o or Claude) classifies exceptions and parses warehouse emails
- Confidence threshold of 0.70: below this, the exception is escalated automatically
- No auto-posting to NetSuite: a person signs off every export
- Full audit trail: the AI suggestion and the human decision are stored separately

---

*Prepared by Olayinka Bello · [linkedin.com/in/olayinka-bello-mba-04960b12a](https://www.linkedin.com/in/olayinka-bello-mba-04960b12a) · [Portfolio](https://olayinka08.github.io)*
