# Architecture

Canonical source: [`docs/architecture.md`](https://github.com/Anonify-v2-0/Anonify2.0/blob/main/docs/architecture.md).

---

## 1. The four layers

The system keeps four things separate, and most of its correctness comes from refusing to blur them.

```mermaid
flowchart TD
    A["A · SOURCE<br/>The uploaded bytes.<br/>Sealed, checksummed, never mutated."]
    B["B · NORMALIZED<br/>Pages, spans with geometry, runs, sheets, regions.<br/>One vocabulary for every format."]
    C["C · REDACTIONS<br/>suggested → accepted / rejected.<br/>The record of intent. The only source of truth."]
    D["D · OUTPUT<br/>A new document.<br/>Verified, checksummed, then delivered."]
    A -- extract --> B
    B -- detect --> C
    C -- "apply: A + accepted C" --> D
    A -. "read on every export, never edited" .-> D
```

| Layer | Lives in | Notes |
| --- | --- | --- |
| **A. Source** | Blob storage, AES-256-GCM | Never edited in place. Export always reads A, never D. |
| **B. Normalized** | `lib/documents/*`, `types/document.ts` | Also encrypted — it contains the document's text. |
| **C. Redactions** | `types/redaction.ts`, `lib/redaction/*` | Rows in Postgres. Detections become *suggestions*. |
| **D. Output** | `lib/redaction/export.ts` | Regenerated on demand; deterministic from A + C. |

### Why A and D never touch

The source is never modified, so a bad redaction is a bad **export**, not a lost document. Re-export with different decisions and you get a different D from the same A. This also means "undo" at the document level is free: nothing was destroyed.

### Why C is separate from detection

A detector's output is a **proposal**. A redaction is a **decision**. Keeping them as different words in different columns is what makes the human step real rather than decorative — the exporter filters on `status === "accepted"` and cannot be talked into anything else. A suggestion nobody accepted appears in the export untouched, and there is a test asserting exactly that.

---

## 2. Request paths

```mermaid
sequenceDiagram
    autonumber
    participant B as Browser
    participant S as Server routes
    participant BL as Blob storage
    participant W as Durable run

    B->>S: POST /api/documents
    Note right of S: reserve, quota, rate limit<br/>row created with status uploading
    S-->>B: id + pathname
    B->>S: POST /api/upload/token
    Note right of S: validate path ownership
    S-->>B: scoped upload token
    B->>BL: upload the file directly, never through a function
    B->>S: POST /api/documents/:id/process
    S->>W: start processDocument
    S-->>B: runId
    B->>S: GET /api/documents/:id/stream
    W-->>B: SSE progress — ingest, extract, normalize, detect
    Note over B: review: accept · reject · manual · rules
    B->>S: POST /api/documents/:id/export
    Note right of S: build plan → generate → VERIFY
    S-->>B: signed, short-lived download URL
```

### Why uploads go browser → Blob

A serverless function has a request body limit and a duration budget; a 50 MiB file has neither reason nor need to pass through one. The browser uploads directly, which means the server never buffers the file and the progress bar reflects the real transfer.

The cost is that the bytes land in storage before the server has seen them. The pipeline's first step closes that window: it fetches them, sniffs what they actually are, checksums, seals them under a fresh per-document key, and deletes the plaintext upload. **That short interval is the only time the file exists unencrypted at rest**, and it is stated plainly rather than glossed over.

### Why processing is a durable workflow

Extraction, OCR and model calls are slow and fail in uninteresting ways. Running them inside a request means a timeout loses the work; running them in a background promise means a cold start loses it silently.

Each stage is a `"use step"` function: retried independently, results persisted, and the run resumes from the last completed step rather than the beginning. A provider timing out costs a retry, never the upload. See [[Processing Workflow]].

Exporting a batch is a durable run for the same reason and with the same shape: one step per document, progress on a row rather than in the response, so the work survives the request that asked for it and the reviewer can close the window, watch progress from a button, or stop it.

---

## 3. Identity, without accounts

There are no accounts. Identity comes from a **server-issued random session id** in an httpOnly cookie, split into three derived keys — because the three questions have different right answers:

| Key | Derived from | Answers |
| --- | --- | --- |
| `ownerKey` | session id | "Is this document yours?" |
| `quotaKey` | session id + coarsened IP | "Have you used your daily allowance?" |
| `networkKey` | coarsened IP | "Are you hammering this endpoint?" |

Ownership uses the session alone, so a document does not become unreachable when the user's IP changes. Quota and rate limiting bring in the network, so clearing a cookie does not hand out a fresh allowance. Addresses are coarsened to **/24 and /48** before hashing, and only the salted hashes are stored.

No browser fingerprinting, and no MAC addresses — a browser cannot expose one, and a design that assumes otherwise is both insecure and simply wrong.

A document id alone never authorizes anything: every read re-derives the caller's identity and compares. A document that exists but belongs to someone else is reported as **404, not 403**, so ownership is not probeable by id.

---

## 4. Encryption

Envelope encryption, everywhere bytes are stored:

```mermaid
flowchart LR
    MK["Master key<br/>ENCRYPTION_KEY, server-held"]
    DK["Random 256-bit data key<br/>one per document"]
    ROW["Wrapped key on the document row"]
    SRC["Document bytes"]
    NRM["Normalized model"]
    EXP["Each export"]

    DK -- "AES-256-GCM" --> SRC
    DK -- "AES-256-GCM" --> NRM
    DK -- "AES-256-GCM" --> EXP
    MK -- seals --> DK
    DK --> ROW
```

Every document gets its own data key. The key is **random** — never derived from an IP, a MAC, browser behaviour or network activity, all of which are attacker-controlled and unstable. GCM means tampering is detected rather than silently decrypted into garbage.

SHA-256 appears in this system in exactly three places, all of them hashing: integrity checksums, identity derivation, and download-token signing (HMAC). It is not encryption and is never used as though it were.

Blob URLs are treated as opaque server-side handles. They are **never handed to a client**; downloads go through a route that re-checks ownership, verifies the stored checksum, and only then streams bytes.

---

## 5. Verification as a gate

The exporters are tested, but a redaction tool should not take its own word for it on the file it is about to hand back.

Every export is re-opened and read the way an adversary would — extracted PDF text, every OOXML part, every sheet including hidden ones — and any accepted value still present **fails the export**. The file is not saved, no download link is issued, and the user is told the export was refused.

`tests/security.test.ts` is the same idea as a test suite: twenty-one attempts to recover a redacted value from a produced artifact, all of which must fail.

Detail: [[Security Model]].

---

## 6. Layout

```
app/
  page.tsx                     landing (static)
  documents/                   this session's documents
  workspace/[documentId]/      the editor
  api/
    documents/                 reserve, list
    documents/[id]/            read, extend, delete
      process/ stream/         start the run, read its events
      content/ source/         normalized model, decrypted bytes
      redactions/ rules/       the review record
      export/ download/        generate, then serve
    upload/token/              scoped client-upload tokens
    cron/cleanup/              expiry sweep

lib/
  ai/          gateway, prompts, schemas, orchestration
  documents/   formats.ts — the register every other list derives from
               pdf | docx | xlsx | image | csv/tsv | txt | rtf | eml | pptx
               mbox/ — a container: splits into messages, never extracted
               ooxml/ — package access and run surgery, shared by docx + pptx
               shared/ — text streams, ranges, and the atom map RTF and the
               HTML inside an email both use
               purge, retention, detection of what a file actually is
  redaction/   detectors, entities, model, apply, validation, export
  security/    fingerprint, access-control, rate-limit, usage, signed-url
  storage/     drivers, blob, encryption, integrity
  workflows/   the durable pipeline, cleanup

store/         Redux Toolkit: document, redactions, editor, processing, ui
types/         the shared vocabulary
tests/         unit, integration, and the adversarial suite
```

Processing logic is independent of React. **Nothing in `lib/` imports a component**, which is why the same extraction and export code runs in a workflow step, in a route handler, and in a test against a real file.

---

## 7. Deliberate limits

Worth knowing before trusting this with something that matters:

- **Rasterized PDF pages lose their text layer.** A page carrying a redaction becomes an image, so it is no longer selectable or screen-reader accessible. Pages without redactions keep their text. ([#40](https://github.com/Anonify-v2-0/Anonify2.0/issues/40))
- **Blur and pixelate are weaker than solid fill.** Both destroy the source pixels in the export, but heavily blurred content can in principle be attacked. Solid black is the default for that reason.
- **Detection is an assist, not a guarantee.** No detector finds everything. The reviewer is the control, which is why the UI never implies completeness.
- **The demo is anonymous.** Anyone with the session cookie is the owner. Appropriate for a temporary demo; not for a multi-tenant product.
- **A batch is processed a few documents at a time.** How many is configurable and bounded, so a document in a large batch waits its turn rather than starting immediately. It shows as queued and starts on its own.

---

## 8. How much happens at once

`lib/documents/batch-config.ts`, `lib/documents/admission.ts`

| Setting | Env | Demo | Self-hosted | What it bounds |
| --- | --- | --- | --- | --- |
| `maxFiles` | `ANONIFY_BATCH_MAX_FILES` | 20 | 50 | documents in one batch |
| `processing` | `ANONIFY_BATCH_PROCESSING` | 3 | 6 | one owner's documents processing at once |
| `exporting` | `ANONIFY_BATCH_EXPORTING` | 2 | 4 | documents exported at once inside one batch export |

**Rate is not concurrency.** Rate limits ration callers arriving here and refusing is the correct answer. Concurrency bounds how much this instance does at once, and the correct answer there is *wait*, not *refuse* — the document is already uploaded. A third mechanism, pacing external services, is documented in [[Configuration]].

---

## 9. Client architecture

The editor's state model — the Redux store, its five slices, undo/redo, the occurrence-grouping selector that drives the whole review UX, and the hooks over it — is documented in [`docs/client-state.md`](https://github.com/Anonify-v2-0/Anonify2.0/blob/main/docs/client-state.md), and the component tree in [`docs/editor.md`](https://github.com/Anonify-v2-0/Anonify2.0/blob/main/docs/editor.md).

The visual language itself — palette, typography, motion, the redaction visual vocabulary, responsive composition — is [`DESIGN.md`](https://github.com/Anonify-v2-0/Anonify2.0/blob/main/DESIGN.md).

---

## See also

- [[Processing Workflow]] · [[Redaction Engine]] · [[Data Model]] · [[Security Model]] · [[API Reference]]
