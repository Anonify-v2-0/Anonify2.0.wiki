# Roadmap

What is planned, in flight, or wanted — drawn from the [open issues](https://github.com/Anonify-v2-0/Anonify2.0/issues) and [`CONTRIBUTING.md` §3](https://github.com/Anonify-v2-0/Anonify2.0/blob/main/CONTRIBUTING.md).

Issue numbers are canonical. If this page and an issue disagree, the issue is right.

---

## Where things stand

Released: **v1.1.0**. Eleven formats, batches, presets, per-category anonymisation methods, verified exports with a report, durable processing, configurable limits, a container stack CI exercises on every PR, and a Vercel Hobby deployment path.

Almost everything below is either **depth on something that already works** or **a claim that has not been measured**.

---

## 1. Formats and fidelity

| | Issue | Why it matters |
| --- | --- | --- |
| **PDF: preserve the text layer** | [#40](https://github.com/Anonify-v2-0/Anonify2.0/issues/40) `enhancement` `help wanted` | The one with the most leverage per line of code. Today a page carrying a redaction is **rasterized** — that guarantees removal, but the whole page loses selectable, searchable, screen-reader-accessible text, including everything never redacted. The fix is content-stream surgery: removing the specific text-showing operators rather than flattening. Genuinely hard across arbitrary fonts and encodings, and **nearly right means leaking** — so it must land behind the same verification gate as everything else (invariant 4). |
| **HTML email bodies as HTML** | [#101](https://github.com/Anonify-v2-0/Anonify2.0/issues/101) `enhancement` `ux` `formats` | `text/html` parts are flattened to visible text at **both** processing and rendering. `parseHtmlText` already produces a rich `HtmlText` — visible text, atoms, attribute values — and `extract.ts` throws away everything except `.text`. The atom map linking visible characters back to markup byte ranges never reaches the normalized model, so tables, lists and emphasis become a wall of monospaced text. |
| **PST: Outlook archives** | [#90](https://github.com/Anonify-v2-0/Anonify2.0/issues/90) `enhancement` `formats` | The form corporate email takes when someone exports it for archival or discovery. Like MBOX it is a mailbox-as-a-file; **unlike** MBOX it is an opaque binary container (B-Tree nodes, PFF/LTP/PC/NID structures, several encoding schemes across Outlook versions) with no native Node parser. That is the real cost, and it is why PST comes *after* MBOX — which proved the container→batch path works at scale. |

---

## 2. Performance and scale

| | Issue | Why it matters |
| --- | --- | --- |
| **Stream the email pipeline** | [#102](https://github.com/Anonify-v2-0/Anonify2.0/issues/102) `enhancement` `performance` | The entire email pipeline is **whole-file, in-memory at every stage**: upload buffers the file, ingest pulls the whole sealed blob, decode turns the message into one Latin-1 string, parse builds the full MIME tree, and MBOX splitting holds the whole mailbox. The current caps (50 MiB upload, 16 MiB decoded EML text, 32–64 MiB MBOX) exist *because* there is no streaming — they bound peak memory rather than enabling larger files. Streaming is what would let those numbers be about policy instead of about RAM. |

---

## 3. Detection quality — the unmeasured claims

> **We want this and we do not have it.** These do not require understanding the whole codebase, and they test claims nobody has checked.

| | Issue | What it asks |
| --- | --- | --- |
| **Does deterministic-first actually save tokens?** | [#55](https://github.com/Anonify-v2-0/Anonify2.0/issues/55) `help wanted` `benchmark` | The architecture makes a specific, falsifiable claim: regex first, then a narrow contextual question, then local expansion, costs dramatically fewer tokens than sending the document to a model — at comparable or better quality. **That could be wrong.** Measure: tokens with detectors on vs. off; how much of the result comes from regex, from the model, from expansion; calls saved by expansion as a function of value repetition; cost per document by model; wall-clock per stage. |
| **A labelled corpus** | [#57](https://github.com/Anonify-v2-0/Anonify2.0/issues/57) `help wanted` `benchmark` | Precision and recall cannot be computed without ground truth, and there is none. Needs per-category scores and **weighted** false positives — a wrongly flagged word costs a click, a missed SSN costs a leak, and those must not be averaged as if they were the same error. **Constraint: never a document containing somebody's actual personal data.** Synthetic fixtures, or a cited public corpus. |
| **Benchmark two models** | [#59](https://github.com/Anonify-v2-0/Anonify2.0/issues/59) `good first issue` `benchmark` | The smallest useful version of the above: run the pipeline over the synthetic fixtures with two `AI_MODEL` values and compare. Cost per document, the cost/quality frontier, token savings from deterministic-first, throughput vs. concurrency, a per-category recall heatmap. |
| **Non-English detection** | [#43](https://github.com/Anonify-v2-0/Anonify2.0/issues/43) `enhancement` `help wanted` | Detectors are built around English — `DOB` and `Account` keyword anchors, English street suffixes, English name heuristics — and so are the prompts. Run this over a German, French or Japanese document and it finds structured formats and very little else. **The failure is silent**, which is the worst shape it could take. Needs locale-aware patterns, per-language prompt variants, and some signal in the UI about which locale was assumed. Contributions for **one language you actually speak** are welcome on their own. |

---

## 4. Testing

| | Issue | What it asks |
| --- | --- | --- |
| **A fake model provider** | [#30](https://github.com/Anonify-v2-0/Anonify2.0/issues/30) `good first issue` `help wanted` | **The highest-leverage missing test in the project.** `analyzeDocument` orchestrates a lot and none of it is covered, because every path wants a provider. A fake returning scripted structured output would let chunking, concurrency, dedupe, the "provider failed, keep going" path — and above all the **locate-or-discard rule** (invariant 5) — be tested deterministically. That last one is the single most important behaviour in the detection layer and nothing asserts it. |
| **Browser end-to-end tests** | [#35](https://github.com/Anonify-v2-0/Anonify2.0/issues/35) `testing` | `pnpm smoke` covers the wiring but never touches the editor. Nothing drives the canvas, the inspector or the export dialog. Wanted: Playwright tests per format that upload, accept and reject on the canvas and in the inspector, draw a manual region, export, download, and **assert the accepted values are not in the bytes** — the same standard `tests/security.test.ts` sets. |
| **OCR tests** | [#33](https://github.com/Anonify-v2-0/Anonify2.0/issues/33) `testing` | `extractImage` and `ocrImage` have no coverage; the obstacle is that tesseract.js downloads `eng.traineddata` on first use. Wanted: a small committed fixture, pinned and cached language data, and assertions on the **geometry** — OCR spans are what the image canvas and the exporter both place redactions from, so a test that only checks the words would pass while every box was in the wrong place. |

---

## 5. Accessibility and input

| | Issue | What it asks |
| --- | --- | --- |
| **A real screen-reader pass** | [#42](https://github.com/Anonify-v2-0/Anonify2.0/issues/42) `accessibility` `help wanted` | The mechanical half has landed: canvas redactions are labelled, focusable and carry `aria-pressed`; per-word hit targets are out of the tab order because a page of prose as hundreds of tab stops is worse than none; the inspector is a real list of buttons; a live region reports where review stands. What remains cannot be done by reading code — whether reviewing a document this way is genuinely **workable**, and whether announcements drown the user on a page with 80 suggestions. Colour-contrast verification against WCAG is the second half. |
| **Touch: draw a region with a finger** | [#45](https://github.com/Anonify-v2-0/Anonify2.0/issues/45) `good first issue` `ux` | Region drawing is implemented with mouse events, so on a tablet or phone the tool is selectable and does nothing. Manual region drawing is the fallback for everything detection misses — **on touch the escape hatch is missing entirely.** Needs pointer events and hit targets sized for a finger, on both the image canvas and the PDF canvas. |

---

## Recently landed

For context on where the current shape came from:

| | Issue |
| --- | --- |
| MBOX: a mailbox as a batch | [#88](https://github.com/Anonify-v2-0/Anonify2.0/issues/88) |
| Anonymisation beyond masking: per-category methods, variants, restore | [#87](https://github.com/Anonify-v2-0/Anonify2.0/issues/87) |
| Pace and retry the external services, and make their limits configurable | [#96](https://github.com/Anonify-v2-0/Anonify2.0/issues/96) |
| Batch concurrency, made bounded and configurable | [#94](https://github.com/Anonify-v2-0/Anonify2.0/issues/94) |
| EML attachments become child documents of their own | [#74](https://github.com/Anonify-v2-0/Anonify2.0/issues/74) |
| Redaction presets as named detector and category sets | [#54](https://github.com/Anonify-v2-0/Anonify2.0/issues/54) |
| An export report: what was removed, by category and count | [#50](https://github.com/Anonify-v2-0/Anonify2.0/issues/50) |
| Batch upload, with review carried across documents | [#52](https://github.com/Anonify-v2-0/Anonify2.0/issues/52) |
| Selectable OCR provider | [#58](https://github.com/Anonify-v2-0/Anonify2.0/issues/58) |
| Keyboard-reachable redactions and announced review state | [#56](https://github.com/Anonify-v2-0/Anonify2.0/issues/56) |
| Deployment on Vercel Hobby, and the docs for it | [#53](https://github.com/Anonify-v2-0/Anonify2.0/issues/53) |
| Documentation for the API, data model, client state, editor, security internals | [#76](https://github.com/Anonify-v2-0/Anonify2.0/issues/76)–[#84](https://github.com/Anonify-v2-0/Anonify2.0/issues/84) |

---

## What is deliberately **not** on the roadmap

Things people reasonably ask for that this project is not doing. Reasons in [[Contributing]].

- **Accounts and auth.** Ownership already flows through one function (`requireDocument`), so swapping the identity source is a small change — but the main line will not carry multi-tenant complexity. Fork it.
- **Telemetry that leaves the machine.** Usage counters are rows in your own database. Nothing phones home.
- **Vendor lock-in.** Vercel Blob, Neon and the AI Gateway are the *deployed* defaults, not requirements. A code path that only works on Vercel is a **bug** — report it as one.
- **Compliance-named presets.** A preset called "HIPAA" is a worse outcome than having no presets at all. Enforced at import, not merely documented. See [[Redaction Presets]].

---

## See also

- [[Good First Issues]] — where to start
- [[Contributing]] — the invariants a change has to respect
- [[Testing and Benchmarks]] — what to measure and how to submit it
