# FAQ

---

## Using it

### Does it actually remove the text, or just cover it?

**Removes.** That is the whole product. A PDF page carrying an accepted redaction is rasterized with the boxes burned in and rebuilt from that raster; DOCX text nodes are edited in place; XLSX cells are rewritten and dependent formulas dropped; image pixels are replaced and the file re-encoded.

And it is checked rather than promised: every export is re-opened and read the way an adversary would, and **a surviving value fails the export**. See [[Security Model]].

### Can I trust it to find everything?

**No, and it does not claim to.** No detector finds everything. The reviewer is the control, which is why the interface never implies completeness and why accepting a suggestion is a deliberate act.

Verification proves absence of **the accepted strings**, not absence of the information. If a document says *the CEO of the company on Elm Street*, removing the name does not remove the identification. That is a judgement call, and it belongs to the person reviewing.

### Do I need an AI key?

No. Without `AI_GATEWAY_API_KEY`, pattern detection, manual redaction, global rules and export all work — only the contextual model pass is skipped. That is also the only way CI runs.

### Does anything leave my machine?

In the fully-local setup, **nothing**. Postgres and MinIO run in Docker, OCR runs through Tesseract, and no external service is involved at any point. There is no telemetry in any configuration — usage counters are rows in your own database.

If you configure Mistral OCR or the AI Gateway, then document content goes to those services, as it must.

### Why are there no accounts?

Because this repo is meant to be cloned and run on your own machine, against your own database and storage. There is nobody else on your instance.

The hosted demo is anonymous by design: a server-issued session cookie is the identity, and whoever holds it owns those documents. That is appropriate for a temporary demo and inappropriate for a multi-tenant product — which is fine, because it is not one.

If you need multi-user with real identities, fork it. Ownership already flows through one function (`requireDocument`), so swapping the identity source is a small change.

### Why does a preset never mention a regulation?

A preset called "HIPAA" that somebody applies and then believes they have a compliant document is a **worse outcome than having no presets at all**. It turns a tool that helps into one that misleads, on exactly the question where being misled is most expensive.

So presets are named for what they search for, never for what they achieve — and the rule is enforced, not documented: a preset whose id, label or description contains a regulation's name or a compliance claim fails validation at import. See [[Redaction Presets]].

### My redacted PDF page is no longer selectable text. Why?

Because the page was rasterized, which is what makes the removal real. Pages **without** redactions are copied through and keep their text.

Preserving the text layer through content-stream surgery is the open item with the most leverage per line of code — [#40](https://github.com/Anonify-v2-0/Anonify2.0/issues/40).

### Is blur as safe as a black box?

No, and the export dialog says so. Both destroy the source pixels in the output, but a blurred region of known text is a puzzle with a small answer space, and heavy blurring has been attacked in public research. **Solid fill is the default**, and text is always filled solid regardless of the chosen style.

The export report records **how** each removal was applied, because solid removal and blur are not the same guarantee.

### What happens to an email's attachments?

Each attachment in a supported format becomes a **child document of its own** — its own run, its own extraction, its own review — is redacted, and is substituted back into the message. A message with attachments therefore arrives as a batch.

### What does uploading a mailbox do?

An `.mbox` is not a document, it is hundreds of them. It **expands** into a batch: one document per message, each indistinguishable from the same `.eml` uploaded off a desktop.

The mailbox itself is never redacted as a file; the batch archive is the output. And the decisions you make carry across every message — "this recurring name is a colleague, not a subject" answered once and applied to nine hundred messages is work nobody would do by hand.

### How long do documents last?

1h / 6h / 24h / 3 days, chosen per document. A scheduled sweep then deletes the source, the normalized model, every export and the row. Retention can be extended, but the new expiry is computed **from creation** and capped at 72 hours.

> **If you self-host, you have to run that sweep yourself.** Nothing outside Vercel reads `vercel.json`. See [[Deployment]].

---

## Running it

### Do I need Docker?

For the fully-local path, yes — it runs Postgres and MinIO. Without Docker, leave `STORAGE_DRIVER` unset and uploads go to `.anonify-storage/` on disk; you still need a Postgres somewhere, because the redaction record lives in it.

### Can I rotate `ENCRYPTION_KEY`?

Not casually. Documents are sealed with per-document keys **wrapped by it**, so a new one does not reset anything — it makes everything already stored permanently unreadable. There is no recovery, by design. `pnpm setup` offers to reuse the existing key for exactly this reason.

### Why is my self-hosted install rationing me?

It should not be — the `self-hosted` profile sets every daily quota to `0` (unlimited). There is nobody to ration against, and a quota there is indistinguishable from the software being broken. Check `ANONIFY_PROFILE`.

### Can I run this on Vercel's free plan?

Yes, and there is a documented path for it — but five Hobby limits shape it, and a Hobby deploy has real ceilings on upload size, storage and monthly workflow events. See [[Deployment]].

### Which OCR engine should I pick?

Tesseract locates text per **word**, Mistral per **block** (roughly a paragraph), so a redaction over a block covers the whole block. Mistral reads difficult scans better; **Tesseract redacts more precisely and needs no account.**

### Does it work on non-English documents?

OCR does — pick the language with `OCR_TESSERACT_LANGUAGE`. **Detection does not, really.** The detectors and prompts are English-shaped, and the failure is silent: you get a short suggestion list with no indication that the tool was only ever half looking. [#43](https://github.com/Anonify-v2-0/Anonify2.0/issues/43) tracks it, and a contribution for one language you actually speak is welcome on its own.

---

## The project

### How is this different from Anonify v1?

v1 was a Flask + React service: `pdfminer.six` extraction, a spaCy NER model fine-tuned on a Kaggle PII dataset, masking, and a rebuild with `reportlab`.

It got the hardest thing right — because it **rebuilt the PDF from text rather than drawing over the original**, the redacted content genuinely was not in the output. This version inherits that principle rather than replacing it.

What drove the rewrite:

| | v1 | v2 |
| --- | --- | --- |
| **Formats** | PDF | PDF, DOCX, XLSX, PPTX, EML, MBOX, CSV, TSV, TXT, RTF, images |
| **Fidelity** | Document rebuilt as plain text — layout, fonts, tables, images gone | Format-native: DOCX edited in place byte-identically, XLSX cells rewritten, only redacted PDF pages rasterized |
| **Who decides** | High / Med / Low, applied globally | Every suggestion accepted or rejected individually |
| **Manual control** | None | Click a word, drag a region, redact a cell/row/column, apply a rule everywhere |
| **Detection** | Fixed NER labels | Validated patterns + contextual model pass + local expansion |
| **Proof** | Trusted by construction | Every export re-opened and read adversarially; a surviving value **fails the export** |
| **Processing** | In-request, Socket.io | Durable workflow — retryable steps, resumable stream |
| **At rest** | Files on disk in the container | Per-document AES-256-GCM, TTL, scheduled purge |
| **Access** | Path-based | Session ownership on every read; signed, short-lived, checksum-verified downloads |
| **Weight** | `en_core_web_lg` + a fine-tuned model, hundreds of MB resident | Regex first; a small model asked one narrow question |

### Why a language model at all, if regexes are better?

Because they are better at **different things**, and the boundary is the interesting part.

A model is genuinely better at **contextual judgement**: `Customer: Apple Inc. / Account manager: John Smith` needs a reader that understands roles, not a tagger that emits entity types. Extending coverage becomes a prompt and a schema rather than a labelling effort.

But it is worse at everything a regular expression already does well — it is non-deterministic, costs money per token, and can produce a value that was never in the document. So deterministic detectors run first, and they are **strictly stronger** than the NER they replaced for structured data:

| | v1 (spaCy NER) | v2 (deterministic first) |
| --- | --- | --- |
| Card numbers | Tagged if the model learned the shape | **Luhn checked** — an order number is not a card |
| Social Security numbers | Pattern-shaped | Structurally validated — area ≠ `000`/`666` |
| Account numbers | `ID` label, context-free | Only when **labelled** as an account |
| Dates of birth | `DATE`, indistinguishable from an invoice date | Only when preceded by `DOB` / `born` |
| API keys, IBANs | Not in the label set | Recognized by shape |

The model is asked only what the detectors cannot settle, once per chunk — and its answers are **located, never trusted**.

### Has the cost claim been measured?

**No.** That is the standing ask, and it is the most useful thing anyone can contribute. See [[Testing and Benchmarks]] and [#55](https://github.com/Anonify-v2-0/Anonify2.0/issues/55).

### What is the license?

[Apache-2.0](https://github.com/Anonify-v2-0/Anonify2.0/blob/main/LICENSE). Use it, fork it, run it commercially, deploy it inside a company — the patent grant is there so nobody's legal team has to think about it.

Section 7 is worth reading rather than skimming: this software comes with **no warranty, including no warranty that any particular value was removed from any particular file.** That is not boilerplate here. Anonify verifies every export against the values you accepted and refuses to deliver one that fails — but verification can only look for what it was told to look for, and the decision about what to accept was yours. **Check the file before you send it.**

### I found a way to recover a redacted value. What do I do?

Report it privately first — the [Security tab](https://github.com/Anonify-v2-0/Anonify2.0/security) → *Report a vulnerability*. Please do not open a public issue that demonstrates the bypass: this repo is cloned and run by people on their own documents, and a public recipe reaches them before a fix does. See [[Security Model]] §10.
