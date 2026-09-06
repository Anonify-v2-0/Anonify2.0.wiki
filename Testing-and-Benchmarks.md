# Testing and Benchmarks

---

## 1. The suites

```bash
pnpm test      # unit and adversarial suites
pnpm test:db   # the Postgres-backed suites (needs TEST_DATABASE_URL)
pnpm smoke     # every format, against a running instance
pnpm bench     # extraction and export, timed over large documents
```

### `tests/security.test.ts` — twenty-one recovery attempts

Takes each exported artifact and tries to get the sensitive value **back out**:

- PDF text extraction
- raw byte scans with glyph spacing stripped
- annotation objects
- every OOXML part
- hidden sheets and hidden rows
- cached formula results
- the shared string table
- sampled pixels
- EXIF

All twenty-one must fail.

### `tests/adversarial.test.ts` — one pass over every format

Through the real export path, asserting **three** things each:

1. the accepted value is gone, read in that format's own terms;
2. a **rejected** value is still there — a redactor that empties the file passes the first test and is useless;
3. the artifact still opens as what it claims to be.

It also includes cases for formats not yet handled, so an unsupported file is refused rather than half-read.

### `tests/export.test.ts`

End-to-end redaction per format, **including** that a suggestion the user never accepted is still present in the output. That is invariant 2 as an assertion.

### `tests/detectors.test.ts`

That an order number is not reported as a card, and a date is only a birth date when it is labelled as one. Also that the module-level `g`-flagged regexes reset `lastIndex` — a stateful regex silently returning different results on its second call is a classic and very quiet bug.

### `tests/integration/` — the database-backed suites

Two things are tested here rather than in unit tests, deliberately:

- **Expiry cleanup's ordering guarantee** — storage first, the row second, and only if the storage actually went.
- **Quota accounting's atomicity and charge-once behaviour.**

Both are properties of the **row** rather than of the function, and a fake would agree with whatever the code did.

They need a throwaway database:

```bash
export TEST_DATABASE_URL=postgresql://anonify:anonify@localhost:5432/anonify_test
DATABASE_URL="$TEST_DATABASE_URL" pnpm db:migrate:deploy
pnpm test:db
```

Never point it at `DATABASE_URL` — these suites create and delete rows. Unset means they skip and `pnpm test` still passes.

### `scripts/smoke.ts` — not a unit test

It drives a **running** instance over HTTP: uploading a synthetic document of each supported format, and opening the downloaded export the way an adversary would — reparsing a CSV as a grid, reparsing a message with an **independent** MIME library, unzipping a deck and reading the notes and the master, sampling an image's pixels.

It also reads the delivered **report** bytes and fails if a redacted value appears in them.

```bash
pnpm smoke
pnpm smoke --only=eml
```

CI runs it against the compose stack on every pull request, which is how the container's assembly gets checked at all — a missing native library or an unreachable workflow world passes every test above and fails here.

---

## 2. What CI runs

| Job | What it does |
| --- | --- |
| `lint`, `typecheck`, `test`, `build` | In parallel. |
| Migration check | Applies migrations to an empty database. |
| Database tests | `pnpm test:db` against a real Postgres. |
| Compose stack | Builds the images and runs `pnpm smoke` against them. |

CI runs **without** `AI_GATEWAY_API_KEY`, so the whole suite passes on deterministic detection alone. That is deliberate: detection is an assist, and losing it must never cost the user the document.

---

## 3. How to write a test here

A change to redaction behaviour needs a test that **reads the produced artifact**, not one that asserts a function was called. Build a real file, redact it, then try to get the value back out.

Three bugs were found exactly this way, and none would have been caught by mocking:

| Bug | How it hid |
| --- | --- |
| sharp silently ignoring a second `resize` | Pixelation kept full detail. The function was called; the pixels were not changed. |
| Undo snapshots aliasing an Immer draft | Undo restored the state it was meant to replace. |
| pdf.js detaching a buffer | The next reader got nothing. |

`tests/fixtures.ts` builds synthetic files of each format. **Never commit a document containing somebody's actual personal data** — a fixture with `john.smith@example.com` proves the same bug.

---

## 4. Benchmarks — wanted, and missing

> **We want this and we do not have it.**

The architecture makes a specific, falsifiable claim, and nobody has measured it:

> Running deterministic detectors first, then asking a model only the contextual question, and expanding repeated values by local search, costs **dramatically fewer tokens** than sending the document to a model — at comparable or better detection quality.

**That could be wrong.** Measuring it is one of the most useful things anyone can contribute, and it does not require understanding the whole codebase. `AiUsage` already records model, input tokens, output tokens, duration and chunk count per task, so the substrate exists.

Tracking issues: [#55](https://github.com/Anonify-v2-0/Anonify2.0/issues/55) (the claim), [#57](https://github.com/Anonify-v2-0/Anonify2.0/issues/57) (a labelled corpus), [#59](https://github.com/Anonify-v2-0/Anonify2.0/issues/59) (two models, a good first issue).

### What to measure

**Cost and throughput**
- Tokens in / out per document, by model
- Cost per document (tokens × the model's published price)
- Wall-clock per stage: extract, normalize, analyze, export
- Documents per minute at a fixed concurrency
- How the numbers scale with page count and PII density

**Quality** — needs a labelled corpus, which is itself a contribution
- Precision and recall **per category** (email, person, address, account, …)
- False positives, **weighted**: a wrongly flagged word costs a click, a missed SSN costs a leak. These are not the same error and must not be averaged as if they were.
- Agreement between models on the same document

**The architectural claim**
- Tokens with deterministic detectors on vs. off
- How much of the final result comes from regex, from the model, and from local expansion
- Model calls saved by expansion, as a function of how often values repeat

### The graphs we would like to see

1. **Cost per document by model** — bar chart, log scale, page count held constant.
2. **Cost vs. quality frontier** — scatter, $ per document against F1, one point per model. The interesting question is where the knee is, and whether the expensive models are buying anything.
3. **Token savings from deterministic-first** — stacked bars, with and without the regex pass, per document type.
4. **Throughput vs. concurrency** — line chart, where the provider's rate limit starts to bite.
5. **Per-category recall heatmap** — model × category. We expect small models to do fine on structured PII and worse on contextual judgement; that should be visible, and **if it is not, the pipeline's premise is wrong**.

Charts should be readable in both light and dark, colourblind-safe, and reproducible from committed data — *a PNG with no numbers behind it is an opinion.*

### How to submit one

1. Put the harness in `benchmarks/`, runnable with one command against a corpus directory.
2. **Do not commit real documents.** Synthetic fixtures (`tests/fixtures.ts` is a starting point), or a public corpus, cited.
3. Commit the raw results as JSON alongside the chart, so a later run can be compared and the numbers can be checked:

```jsonc
{
  "model": "anthropic/claude-haiku-4.5",
  "corpus": "synthetic-invoices-v1",
  "commit": "abc1234",
  "documents": 50,
  "deterministicFirst": true,
  "totals": { "inputTokens": 412000, "outputTokens": 18400, "durationMs": 96000 },
  "perDocument": { "medianMs": 1840, "p95Ms": 3200 },
  "quality": { "precision": 0.94, "recall": 0.88, "byCategory": { "email": { "precision": 1, "recall": 1 } } }
}
```

4. **Say what you didn't measure.** A benchmark that reports only its flattering numbers is worse than none.

---

## 5. Test coverage gaps

Honestly stated, and each one is an open issue:

| Gap | Issue |
| --- | --- |
| `analyzeDocument` orchestration — chunking, concurrency, dedupe, the locate-or-discard rule | [#30](https://github.com/Anonify-v2-0/Anonify2.0/issues/30) |
| The editor UI — canvas, inspector, export dialog | [#35](https://github.com/Anonify-v2-0/Anonify2.0/issues/35) |
| `extractImage` / `ocrImage`, including span **geometry** | [#33](https://github.com/Anonify-v2-0/Anonify2.0/issues/33) |
| Detection quality — no ground truth exists at all | [#57](https://github.com/Anonify-v2-0/Anonify2.0/issues/57) |

---

## See also

- [[Contributing]] · [[Security Model]] · [[Roadmap]] · [[Good First Issues]]
