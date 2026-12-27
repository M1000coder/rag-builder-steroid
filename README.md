# 📚 RAG Builder Steroid

**Chunk, embed and retrieve without guesswork.**

Built for builders of knowledge-base chatbots: twelve calculators with real, standard formulas and live results, favourites, copyable summaries and JSON import/export — plus a local **Corpus log** board to track the real thing. One file, entirely in your browser: the number you need now, without another account or subscription.

![RAG Builder Steroid](assets/hero.svg)

## Proof it calculates, not decorates

Every tool is a named formula over the fields you see — no hidden constants, no invented scores. With the starting values:

- Chunks from corpus: Documents = 1200, Words per doc = 900, Chunk words = 400 → **2,700.00 chunks**
- Embedding cost: Total tokens (millions) = 25, Price per 1M (€) = 0.1 → **2.50 €**
- Vector index size: Vectors = 27000, Dimensions = 1536, Bytes per value = 4 → **0.17 GB**

The test suite re-runs all 12 formulas, checks each result is finite and moves when its inputs move, and verifies the app has no external requests:

```bash
node tests/test.js
```

## Try it in 30 seconds

Open `index.html`, or use the live page: https://m1000coder.github.io/rag-builder-steroid/

Pick a tool, type your numbers, read the result. Add entries to the Corpus log board; everything is remembered on this device only, and Export JSON backs it up.

## The 12 tools

- **Chunks from corpus** (chunks)
- **Embedding cost** (€)
- **Vector index size** (GB)
- **Retrieval context tokens** (tokens)
- **Overlap waste** (%)
- **Recall at k** (%)
- **Answer cost with context** (€)
- **Reindex time** (hours)
- **Storage per document** (KB)
- **Freshness lag** (hours)
- **Citation coverage** (%)
- **Hybrid search gain** (points)

## Honest limits

- Planning estimates only: this page calls no model and stores nothing online. Token counts, prices and speeds vary by provider and hardware — verify on the provider or your own machine before committing.
- Local-first means no shared multi-user sync and no automatic reminders; export JSON to back up or move your board.
- Nothing is uploaded: no tracking, works offline after first load.
