# Good First Issues

Small, self-contained, and genuinely useful. Live list: [`good first issue`](https://github.com/Anonify-v2-0/Anonify2.0/issues?q=is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22) · [`help wanted`](https://github.com/Anonify-v2-0/Anonify2.0/issues?q=is%3Aissue+is%3Aopen+label%3A%22help+wanted%22).

Setup takes about five minutes: [[Getting Started]]. The rules a change has to respect: [[Contributing]].

---

## Start here if you have never opened the codebase

### Benchmark two models on the synthetic fixtures — [#59](https://github.com/Anonify-v2-0/Anonify2.0/issues/59)

> **No need to understand the codebase, and it tests a claim nobody has checked.**

Run the pipeline over the synthetic fixtures with two different `AI_MODEL` values and compare. Cost per document, the cost/quality frontier, token savings from deterministic-first, throughput vs. concurrency, a per-category recall heatmap.

What to measure and how to submit it: [[Testing and Benchmarks]].

---

## Start here if you write TypeScript and want the highest-leverage change

### A fake model provider — [#30](https://github.com/Anonify-v2-0/Anonify2.0/issues/30)

**The highest-leverage missing test in the project.** `analyzeDocument` orchestrates a lot and none of it is covered, because every path through it wants a provider. A fake returning scripted structured output would make all of this testable deterministically, with no network and no bill:

- **chunking** — how a long document is split for the contextual pass
- **concurrency** — several chunks in flight at once
- **dedupe** — the same value found by two paths becomes one suggestion
- **the locate-or-discard rule (invariant 5)** — the model returns text it claims to have seen, we find that text in the source ourselves and throw away what we cannot locate. *This is the single most important behaviour in the detection layer and nothing asserts it.*
- **the "provider failed, keep going" path** — `runStructured` returns `null` rather than throwing, because detection is an assist and losing it must never cost the user the document.

---

## Start here if you work on the frontend

### Touch: draw a region with a finger — [#45](https://github.com/Anonify-v2-0/Anonify2.0/issues/45)

Region drawing is implemented with mouse events. On a tablet or a phone the tool is selectable and **does nothing**.

Manual region drawing is the fallback for everything detection misses, so on touch the escape hatch is missing entirely.

*Done looks like:* pointer events (or touch handlers) so that drawing, moving and resizing work with a finger, with hit targets large enough to be usable — the current handles are sized for a cursor. Worth checking on the **image** canvas and the **PDF** canvas, which draw regions separately.

---

## Start here if you speak a language other than English

### Locale-aware detectors — [#43](https://github.com/Anonify-v2-0/Anonify2.0/issues/43)

The deterministic detectors are built around English: keyword anchors like `DOB` and `Account`, English street suffixes, English name heuristics. The prompts are English too.

Run this over a German, French or Japanese document and the deterministic pass finds structured formats it recognises and **very little else** — and the failure is silent, which is the worst shape it could take.

**Contributions for one language you actually speak are welcome and useful on their own.** This does not need to land all at once.

---

## Start here if you use a screen reader, or care about contrast

### An accessibility pass — [#42](https://github.com/Anonify-v2-0/Anonify2.0/issues/42)

The mechanical half has landed. What remains **cannot be done by reading the code**:

1. **A real screen-reader pass**, by someone who uses one daily. The question is not whether the attributes are present — they are — but whether reviewing a document this way is genuinely workable: whether announcements arrive at the right moments, say enough, and do not drown the user on a page with 80 suggestions.
2. **Colour-contrast verification.** The interface is a dark theme with a red accent and several muted greys, and nothing has been measured against WCAG.

---

## Start here if you like writing tests

### OCR tests with a committed fixture — [#33](https://github.com/Anonify-v2-0/Anonify2.0/issues/33)

`extractImage` and `ocrImage` have no coverage. The obstacle is that tesseract.js downloads `eng.traineddata` on first use, and a test that depends on a 5 MB download is a test that fails in CI for reasons unrelated to the code.

*Done looks like:* a small committed fixture image with known text, language data pinned and cached so the test does not reach the network, and assertions on the **geometry**, not just the text — OCR spans are what the image canvas and the exporter both place redactions from, so a test that only checked the words would pass while every box was in the wrong place.

Most of the plumbing exists: `pnpm ocr:warm` already fetches and verifies the model, and `TESSERACT_CACHE_PATH` already controls where it lands.

### Browser end-to-end tests — [#35](https://github.com/Anonify-v2-0/Anonify2.0/issues/35)

`pnpm smoke` covers the wiring but never touches the editor. Playwright tests per format that upload, accept and reject on the canvas and in the inspector, draw a manual region, export, download, and **assert the accepted values are not in the bytes**. That last assertion is the one that matters.

---

## A contribution that needs no code at all

### A fixture from a format's messier corners

A deck written by Keynote. A message from a mailing-list digest. A CSV a bank exported.

**Every parser bug worth fixing came from a real file shaped in a way nobody predicted.** Make it synthetic — never a document containing somebody's actual personal data — and open an issue with it.

### A labelled corpus — [#57](https://github.com/Anonify-v2-0/Anonify2.0/issues/57)

Precision and recall cannot be computed without ground truth, and there is none. A corpus directory with documents and per-document label files, a documented label format, and a scorer. Same constraint: synthetic, or a public corpus that is cited.

---

## And the one with the most leverage per line of code

### Preserve the PDF text layer — [#40](https://github.com/Anonify-v2-0/Anonify2.0/issues/40)

Not a first issue — hard, valuable, and the last place where removal costs the user something real. Content-stream surgery instead of rasterizing the page, behind the same verification gate as everything else. **Nearly right means leaking.**

---

## Before you open the PR

```bash
pnpm lint && pnpm typecheck && pnpm test && pnpm build
```

One concern per PR, and explain **why** in the commit body — what changed is in the diff. Full checklist: [[Contributing]].
