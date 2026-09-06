# Processing Workflow

Canonical source: [`docs/workflow.md`](https://github.com/Anonify-v2-0/Anonify2.0/blob/main/docs/workflow.md). Failure codes: [`docs/failure-codes.md`](https://github.com/Anonify-v2-0/Anonify2.0/blob/main/docs/failure-codes.md).

---

## 1. Why not a request

Extraction, OCR and model calls are slow and fail in uninteresting ways.

- Inside a request, a timeout **loses the work**.
- In a background promise, a cold start loses it **silently**.

So processing is a durable run. Each stage is a `"use step"` function: retried on its own, its result persisted, so a replay resumes at the first step that has not completed. A provider timing out costs a retry, never the upload.

Durable runs need somewhere to live. On Vercel that is provided; self-hosted it is Postgres, through `@workflow/world-postgres`, and `instrumentation.ts` starts the worker that polls for jobs. **Without that worker a self-hosted install would accept uploads and never process them.**

---

## 2. The steps

```mermaid
flowchart TD
    Q["publishStatus: queued"] --> ING["ingestUpload<br/>fetch, sniff, checksum, seal, delete the plaintext"]
    ING --> ATT{"a message with<br/>attachments?"}
    ATT -- yes --> CH["expandAttachments<br/>each attachment becomes a document with its own run"]
    ATT -- no --> EX
    CH --> EX["extractAndNormalize<br/>re-verify the checksum, dispatch to the format pipeline,<br/>charge the allowance once"]
    EX --> AN["analyze<br/>detectors → contextual pass → expand<br/>every result written with status suggested"]
    AN --> FIN["finish<br/>terminal status, last event, stream closed"]
    ING -. throws .-> F["fail<br/>an error category in the log and a short message<br/>on the row — never the document's content"]
    EX -. throws .-> F
    AN -. throws .-> F
    FIN --> DONE(["status: ready"])
    F --> STOP(["status: failed"])
```

### `ingestUpload` — take ownership of the bytes

The browser uploaded straight to Blob storage, so this is the first moment the server sees the file.

1. Fetch the plaintext upload.
2. Reject empty or oversized files.
3. **Sniff the content.** The declared MIME type and the filename are hints; the magic bytes decide. A `.pdf` that is actually a zip is rejected rather than guessed at.
4. SHA-256 the bytes.
5. Seal under a fresh per-document data key; store as `source.bin`.
6. Delete the plaintext upload.

Idempotent: on replay it sees `sourceBlobKey` already set and returns early rather than re-encrypting under a second key and orphaning the first.

### `expandAttachments` — a message with attachments becomes a batch

A message (`eml`) is parsed for its attachments, and each one becomes a first-class document with its own run, its own extraction and its own review. Every other kind falls straight through, and a message with nothing expandable in it costs one parse.

Expansion runs **here** rather than at reservation — reservation happens before the browser has uploaded anything, so there are no bytes to parse and the declared MIME type is a guess — and **before extraction**, so the children are already queued while the message itself is still being read: a reviewer opening the batch sees the enclosures arriving rather than appearing at the end.

A limit — the parser's or expansion's — is a verdict about **this message**, not weather. Retrying reads the same bytes and reaches the same number, so it is refused whole as `too-complex`; a partly expanded message would look complete and would not be.

Each child's run is started at most once, guarded on the `workflowRunId` column rather than on the step replaying, so a retried step cannot race the first run through the same rows.

### `extractAndNormalize` — one vocabulary from every format

Reads the sealed source back, **re-verifies the checksum** (storage that returns different bytes than it was given is worth catching before those bytes are parsed), and dispatches to the format pipeline — see [[Supported Formats]].

The normalized model is sealed under the same document key and stored **outside the database**. It contains the document's text, and text in a database column is text in every backup and every query log.

This is also where the allowance is charged, because it is the first moment the real cost is known: pages for a document, cells for a grid, slides for a deck, kibibytes of decoded text for a message. Going over stops the pipeline — **it never deletes what the user uploaded.**

The charge is **idempotent**, and it has to be. The step is retried on a storage blip or a cold worker and re-extracts from scratch each time, while the charge happens before the step returns — so a document that failed after charging and succeeded on the next attempt used to be billed twice for one upload. The fact of having charged is recorded on the document's own row, and a retry reads it back before deciding (`chargeDocumentUsage`).

### `analyze` — propose, never decide

Runs the detection pipeline ([[Redaction Engine]]), streaming progress as it goes, and writes every result as a row with `status: "suggested"`.

- For **images** it additionally runs a vision pass over the actual pixels.
- For **spreadsheets**, a column the model judges sensitive is written as **one column-level suggestion** rather than one per cell — because that is the decision the reviewer wants to make, and because ten thousand rows should not become ten thousand list items.

> The pipeline never marks its own findings accepted. There is no code path in which detection produces an `accepted` redaction.

### `finish` / `fail`

Set the terminal status, emit the last event, close the stream. `fail` records an **error category** in the log and a short message on the document — never the document's content.

---

## 3. Streaming

Steps write newline-delimited JSON to the run's durable stream. `GET /api/documents/:id/stream` reads it, converts each line to an SSE frame **with its index**, and serves it with a 15-minute duration. The route is declared `supportsCancellation`, so a client that navigates away tears the invocation down rather than billing until the ceiling.

The client hook (`hooks/use-processing-stream.ts`) tracks the last index it actually saw. On reconnect it asks for `startIndex = last + 1`, so a dropped connection **resumes** rather than replaying the run or missing its middle.

Events carry ids, stages, counts and durations. They **never carry document text** — the stream is a progress channel, not a data channel.

```mermaid
stateDiagram-v2
    [*] --> queued: document.queued
    queued --> extracting: document.extracting
    extracting --> normalizing: document.normalizing
    extracting --> expanded: document.expanded<br/>(a mailbox: it is the batch)
    normalizing --> analyzing: document.ai.started
    analyzing --> analyzing: document.ai.progress ×N
    analyzing --> ready: document.redaction.created<br/>then document.ready
    extracting --> failed: document.failed
    normalizing --> failed: document.failed
    analyzing --> failed: document.failed
    ready --> [*]
    expanded --> [*]
    failed --> [*]
```

`expanded` is the container's ending, and it is **terminal**. A mailbox expands into one document per message and then has nothing left to do: no model to normalize, no suggestions to analyze, no artifact to export. Running it through the remaining stages would mean an extractor that does not exist, and finishing it as `ready` would put it in the batch export as a document that could not be exported.

---

## 4. Batch export

Exporting a batch is a durable run of the same shape: one step per document, progress on a row rather than in the response. The work survives the request that asked for it, so the reviewer can close the window, watch progress from a button, or stop it.

A batch **owns decisions, not processing**. Each document keeps its own run, its own quota accounting, its own failure and its own expiry — so one document failing leaves the rest exactly where they were, and the batch export delivers every document that succeeded, **naming the ones it could not include and why**.

Concurrency inside a batch export is bounded by `ANONIFY_BATCH_EXPORTING` — see [[Configuration]].

---

## 5. Expiry

A second workflow (`lib/workflows/cleanup.ts`) runs every 15 minutes. On Vercel the schedule comes from `vercel.json`; **nothing outside Vercel reads that file**, so a self-hosted install drives it with `pnpm cleanup` from cron, or with the opt-in `scheduler` service in `docker-compose.yml`. See [[Deployment]].

Either way:

1. Mark documents past `expiresAt` as expired, so the workspace stops serving them mid-window.
2. For each expired document, delete every artifact it owns — source, the plaintext upload if ingest never got to it, the normalized model, every export — **then** the row.
3. Prune empty batches and stale rate-limit windows.

A single run is bounded to **50 documents**, so the sweep cannot exceed its function's time budget. A backlog is worked down over successive runs.

**Order matters.** The row is the only thing that knows where the bytes are, so it is deleted **last and only if storage cleared**. A document whose storage failed keeps its record and is retried next run. A blob that is already gone counts as deleted, which is what makes the job idempotent.

A message and the attachments it expanded into share an expiry, so a page of this sweep routinely holds both. Purging the message takes its attachments with it — their rows cascade from its.

Both this sweep and the explicit "delete now" go through the same `purgeDocument`, so there is **one list** of what a document owns. An earlier version of the delete route removed only the source and the export and left the normalized model — which contains the document's text — behind in storage with nothing tracking it.

Retention windows are capped at **72 hours from creation**, and extending recomputes from creation rather than from now. Renewing repeatedly converges on the ceiling instead of walking it forward.

---

## 6. Failure, from the user's side

| Failure | What the user sees | What is true |
| --- | --- | --- |
| Model provider down | Suggestions are sparse or absent | Deterministic detection still ran; manual redaction works |
| Extractor throws | "We couldn't analyze this document" + Retry | Source is untouched |
| Quota exceeded | The limit, and when it resets | Nothing was deleted |
| Stream drops | Reconnects and resumes | Run continues regardless |
| Export verification fails | "did not pass verification and was not saved" | No file was written, no link issued |

The recurring sentence in the error copy — *your original file is safe and was not modified* — is not reassurance. It is the architecture: the source is never mutated, so it is simply true.

### The 14 failure codes

Two rules hold in `lib/workflows/failure.ts`:

1. **The message a user sees always comes from the table**, never from the thrown error. The raw text is read only to pick a code and is then discarded — a parser or driver error is not guaranteed to be free of document content.
2. **`retryable` answers one question**: could running the same pipeline again, right now, produce a different result? An unsupported file type does not become supported on the second attempt, and offering a button that cannot work is worse than offering none.

| Code | Meaning | Retryable |
| --- | --- | --- |
| `unsupported-type` | Not a format Anonify can read. The supported set is generated from the format register. | No |
| `extension-mismatch` | Contents do not match the extension — a `.pdf` that is actually a zip. | No |
| `empty-file` | Zero bytes. | No |
| `too-large` | Larger than this instance's `MAX_UPLOAD_BYTES`. | No |
| `corrupt-source` | The stored copy no longer matches its upload checksum, so it was not read. | No |
| `missing-upload` | The blob was removed before ingest, or the row is gone. | No |
| `too-complex` | More than this instance will read or expand: too many messages or parts, too deeply nested, too much content behind them. Refused whole. | No |
| `empty-container` | A mailbox with no readable messages. Distinct from `empty-file` — telling somebody their 30 MiB archive is empty would send them looking for the wrong problem. | No |
| `quota` | Needs more of today's allowance than is left; resets at midnight UTC. Not retryable even so — a retry pressed before it resets spends a rate-limit token to fail the same way. | No |
| `internal-state` | Stopped partway and cannot resume. Also the fallback for an unrecognised `FatalError`. | No |
| `configuration` | The instance is not fully configured. Needs an administrator, not a retry. | No |
| `storage` | The file store could not be reached. Usually temporary. | **Yes** |
| `database` | The database could not be reached. Usually temporary. | **Yes** |
| `timeout` | Took longer than allowed and was stopped. Usually temporary. | **Yes** |
| `unknown` | Catch-all. The original file was not modified. | **Yes** |

Classification reads the **message text** against an ordered regex list (first match wins), never the error's class or stack. The module imports nothing, so the client can classify a stored code without pulling the server in behind it.

---

## See also

- [[Architecture]] · [[Redaction Engine]] · [[Troubleshooting]] · [[Data Model]]
