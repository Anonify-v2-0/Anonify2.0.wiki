# Glossary

The shared vocabulary. Where a term has a precise meaning in this codebase, that meaning is the one below — several of them are deliberately narrower than their everyday use.

---

### Accepted

A redaction whose `status` is `accepted`. **The exporter reads these and nothing else.** A suggestion nobody accepted appears in the export untouched, and there is a test asserting exactly that. (Invariant 2.)

### Atom map

The structure linking visible characters back to the byte ranges of the markup that produced them. Shared by the RTF pipeline and the HTML inside an email — both are formats where the visible text is not contiguous in the file.

### Batch

Several documents sharing **one review pass and one archive**. A batch owns **decisions, not processing**: each document keeps its own run, quota accounting, failure and expiry, so one failing leaves the rest exactly where they were.

The half that matters is not the upload — it is that a decision made once is not made again on the next file.

### Batch rule

A decision carried across every document in a batch, **including the ones still being analyzed when it was made**.

### Category

What a value *is* — `person`, `email`, `financial`, `government-id`, `api-key`, `face`… Presets select categories; the export report counts by them.

### Confidence

A hint, shown as a band and a percentage so suggestions can be triaged. **Never a probability, never a verdict.**

### Contextual pass

The one question the model is asked: is this mention sensitive *here*? Optional, chunked, and told not to repeat what pattern matching already found. Off without `AI_GATEWAY_API_KEY`.

### Data key

A random 256-bit AES-256-GCM key, **one per document**, sealed under the master key and stored wrapped on the document row. Never derived from anything an attacker controls. (Invariant 8.)

### Degraded

A run where the contextual pass fell short — a rate limit, an empty balance, a bad key, a malformed response. It writes a `document.ai.degraded` event which the usage panel says out loud, because a document reviewed against pattern matching alone must not be indistinguishable from one the model genuinely found nothing in.

### Deterministic detector

A pattern plus, where it matters, a **validator**: Luhn for cards, structural validity for SSNs, a required label for account numbers and dates of birth. Free, reproducible, no tokens. Runs first.

### Expanded

The terminal status of a **container**. A mailbox expands into one document per message and then has nothing left to do — no model to normalize, no suggestions, no artifact to export.

### Expansion (of an occurrence)

Step 5 of the pipeline: a value judged sensitive once is found at its other occurrences by **local string search**. Occurrence 2..n costs a scan, not a request — and cannot come back with a different answer than occurrence 1.

### Export report

The second artifact delivered beside the redacted file: what was removed by category and count, **how** each removal was applied, what the reviewer rejected or never decided, and both checksums. **Counts, never content** — verified before it is stored, the same way the document is.

### Fingerprint

The derived identity. Not browser fingerprinting: a server-issued session id, plus a coarsened network hash for quota and rate-limit purposes. Only salted hashes are stored.

### Global rule

"Redact every occurrence of X" within one document. Searches the normalized model **on the server**, writes one accepted redaction per hit, and never consults a model. Deleting the rule removes exactly the redactions it created.

### Located, not trusted

The rule governing every model answer. The model returns the *text it saw*, never an offset; the application finds that text in the source itself and **discards what it cannot locate**. A model that paraphrases, corrects a typo or invents a plausible value cannot inject it into the document. (Invariant 5.)

### Master key

`ENCRYPTION_KEY`. Server-held, wraps every per-document data key. Rotating it makes everything already stored permanently unreadable.

### Method

*How* a value is removed — solid fill, blur, pixelate, or a per-category anonymisation method such as a variant or substitution. Not the same guarantee, which is why the report records which was used.

### Normalized model

Layer B: pages, spans with geometry, runs, sheets, regions — **one vocabulary for every format**. Encrypted and stored outside the database, because it contains the document's text and text in a column is text in every backup and every query log.

### Occurrence group

The unit the review UI actually presents: one value and all its occurrences, so a decision is taken once rather than seventeen times. Produced by `selectOccurrenceGroups`.

### Pacing vs. retrying

Two different mechanisms in front of an external service. **Pacing** holds a request back until the bucket can afford it, so a limit you know about is never hit. **Retrying** handles the one you did not — a `429`, `5xx` or timeout, with jitter, honouring `Retry-After`. A `401`, `402` or `403` is not retried at all, because no number of tries fixes a bad key or an empty balance.

### Preset

A named set of **detectors and categories**, chosen at upload. It changes *what is looked for* and nothing else. Never named for a regulation or a compliance claim — enforced at import.

### Profile

`ANONIFY_PROFILE`: `self-hosted` (no quotas, permissive limits) or `demo` (small allowances, strict limits). Selects a whole set of defaults at once.

### Quota

A **daily** allowance, per identity per UTC day: pages, cells, slides, KiB of decoded email, images, uploads. Charged **once**, idempotently, at extraction — the first moment the real cost is known. Self-hosted installs have none.

### Rate limit

A **token bucket** rationing callers arriving *here*. Three layers, later winning: profile defaults → `ANONIFY_RATE_LIMIT_<NAME>` → the CLI, which writes to the database and takes effect without a restart.

*Rate is not concurrency:* a rate limit refuses, a concurrency bound makes work wait.

### Rejected

A redaction the reviewer declined. Ignored forever. A test asserts a rejected value is **still present** in the export — a redactor that empties the file would otherwise pass every "the value is gone" check and be useless.

### Signed download token

An HMAC-signed token naming a document, an artifact and an expiry. **300-second TTL**, domain-separated from batch tokens, compared timing-safely, and *necessary but not sufficient*: the route still re-checks ownership and re-hashes the bytes against the export-time checksum.

### Span

A run of text with geometry attached, in the normalized model. What a redaction box is placed from — which is why OCR span geometry, not just OCR text, is what has to be right.

### Step

A `"use step"` function in the durable workflow: retried on its own, its result persisted, so a replay resumes at the first step that has not completed. Ingest, expand, extract-and-normalize, analyze, finish.

### Suggestion

A redaction with `status: "suggested"`. **A proposal, not a decision.** The pipeline never marks its own findings accepted; there is no code path in which it can.

### Value sweep

Alongside the precise per-offset edits, every export also removes the accepted strings **wherever else they appear in the container** — a name in a DOCX header the editor never displayed, an email in a hidden worksheet.

### Verification gate

The check every export passes before delivery: re-open the artifact, read it the way an adversary would, and refuse it if an accepted value survived. The file is not saved and no link is issued. (Invariant 4.)

### World (workflow world)

Where durable runs live. On Vercel the platform supplies it; self-hosted it is Postgres through `@workflow/world-postgres`, with a polling worker started by `instrumentation.ts`.

---

## See also

- [[Architecture]] · [[Redaction Engine]] · [[Security Model]] · [[Data Model]]
