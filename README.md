# Earnings Call Summarizer + Sentiment Extractor

An analyst reads a 40-page earnings call transcript to answer four questions: did guidance change,
what's the biggest risk, how did management sound, and which numbers matter. This notebook answers
all four automatically, and does it for free.

## The pipeline

1. Load and clean the transcript (handles prepared remarks and Q&A together)
2. Chunk it into model-sized pieces
3. Run every sentence through **FinBERT** — a finance-tuned sentiment model, so "aggressive growth"
   doesn't get scored as negative the way a generic sentiment model would
4. Pull guidance changes, risks, and tone out of each chunk with a free LLM call
5. Merge everything into one executive summary

## What actually happened when I ran it

FinBERT scored the sample call at **6 positive / 0 negative / 3 neutral** sentences — consistent
with a call where management raised guidance. On the LLM side, **Cerebras hit its free-tier quota
mid-run (`402 payment required`)** and the code automatically fell back to **Groq**, which produced
this without me touching anything:

> **GUIDANCE CHANGES** — Full-year revenue outlook raised. Next-quarter margins expected roughly
> flat as R&D spend climbs.
> **KEY RISKS** — Hardware division softness (large customers pushed orders to next quarter);
> rising international competition.
> **NUMBERS TO WATCH** — Revenue +12% YoY, gross margin 61%.

That fallback isn't a hypothetical feature — it happened live in the run and the notebook kept going
without an error.

## Free stack

| Layer | Tool |
|---|---|
| Sentiment | FinBERT (Hugging Face, free) |
| Reasoning/summary | Cerebras → Groq → local Ollama (`call_llm()` helper, auto-fallback) |
| Chunking | plain Python, no paid tokenizer service |

No paid API key is required. Cerebras and Groq both have free tiers generous enough to run this
end-to-end; if you exhaust both, it drops to a local Ollama server automatically.

## Run it

Open in Colab → run top to bottom → paste in free Cerebras/Groq keys when prompted (or skip both to
use local Ollama). No transcript file? It auto-generates a sample one so the pipeline still runs.

## Files produced

- `earnings_call_sentiment.csv` — sentiment counts per section
- `executive_summary.txt` — the merged AI summary

---
*Educational/portfolio project. Not investment advice.*
