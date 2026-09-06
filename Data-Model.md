# Data Model

`prisma/schema.prisma` — Postgres via Prisma, twelve models.

Full reference with every column: [`docs/data-model.md`](https://github.com/Anonify-v2-0/Anonify2.0/blob/main/docs/data-model.md).

---

## Four properties to hold in mind

Almost everything in the database is **metadata about bytes that live elsewhere**. The source file, the normalized model, every export and every report are sealed in blob storage and addressed by key. The columns point at them, checksum them, and record what was decided.

1. **Extraction text never sits in the database in the clear.** The normalized model is encrypted and stored outside the row (`normalizedBlobKey`). `Redaction.text` is the one exception, and only because a suggestion the reviewer has not accepted yet still needs to be shown.
2. **The row is the record.** A durable run's progress lives on its row, not in the response that started it, so a window that closes and reopens reads the same truth as the one that began the work.
3. **Charges are idempotent** by writing the fact of having charged back onto the row that produced them. A retried step reads its own row before deciding whether to charge again.
4. **A batch owns decisions, not processing.** Each document keeps its own run, its own quota and its own failure; the batch is only what makes a decision taken in one of them apply to the others.

---

## Entity-relationship overview

```mermaid
erDiagram
    Batch ||--o{ Document : groups
    Batch ||--o{ BatchRule : "carries decisions across files"
    Batch ||--o{ BatchExport : "one archive run"
    Document ||--o{ Document : "Attachments — parentDocumentId"
    Document ||--o{ Redaction : "suggested / accepted / rejected"
    Document ||--o{ GlobalRule : "applied everywhere"
    Document ||--o{ ProcessingEvent : "run history"
    Document ||--o{ ExportArtifact : "generated outputs"
    Document ||--o{ AiUsage : "tokens — unenforced documentId"

    Document {
        string id PK
        string status "queued to ready, or failed"
        string batchId FK
        string parentDocumentId FK
        json metadata
    }
    Redaction {
        string id PK
        string documentId FK
        string status "the exporter reads accepted only"
    }
    Setting {
        string key PK
        json value "written by the rate-limit CLI"
    }
    RateLimit {
        string key PK
        int tokens "token bucket"
    }
    UsageRecord {
        string fingerprint PK
        string date PK
        int used "daily quota"
    }
```

A `Document` is the hub. Most other tables hang off `documentId` and **cascade on delete**, so a purged document takes its redactions, rules, events, exports and AI usage with it.

`Batch` sits to the side: it groups documents for review decisions without coupling their processing.

`Setting`, `RateLimit` and `UsageRecord` are operational tables with no foreign key to a document. `AiUsage` carries a `documentId` for telemetry that the schema does not enforce.

---

## The models

| Model | What it holds |
| --- | --- |
| **`Document`** | The hub. Status, format, blob keys, checksum, wrapped data key, expiry, the run id, the charge record, and a `metadata` JSON. |
| **`Batch`** | A group of documents sharing one review pass and one archive. |
| **`BatchRule`** | A decision carried across every document in a batch — including ones still being analyzed when it was made. |
| **`GlobalRule`** | The same idea within one document: search server-side, write one accepted redaction per hit. Deleting the rule removes exactly what it created. |
| **`BatchExport`** | One archive run. Its `documents` JSON is the progress UI's source of truth. |
| **`Redaction`** | `suggested` → `accepted` / `rejected`. **The exporter reads `accepted` only.** |
| **`ProcessingEvent`** | Run history. Ids, stages, counts, durations — never content. |
| **`ExportArtifact`** | A generated output and its checksum. |
| **`UsageRecord`** | Daily quota consumption, keyed by fingerprint + UTC date. |
| **`AiUsage`** | Token counts per call — what the spend cap is estimated from. |
| **`Setting`** | Runtime settings, written by `pnpm rate-limit set`, read without a restart. |
| **`RateLimit`** | The token buckets. Pruned by the expiry sweep. |

---

## The `Batch` → `Document` → `Attachment` self-relation

The one that deserves a second look. `Document.parentDocumentId` is a self-relation named `"Attachments"`.

An email's attachment is **a document in its own right** — its own run, its own extraction, its own review, its own export — while still being *part of* the message it came from. So it is a child `Document`, and the message that carried it is its parent. A message with attachments becomes a **batch** whose members are the message and its children.

Consequences worth knowing:

- A child's rows cascade from its parent's, so purging the message takes its attachments with it.
- Parent and children share an expiry, so a single sweep page routinely holds both.
- A redacted attachment is substituted back into the message on the message's own export.

The mailbox case is the same shape one level up: an `.mbox` expands into one document per message and then reaches the terminal `expanded` status — it is never extracted and never exported as a file. See [[Processing Workflow]].

---

## `Document.metadata`

A JSON column, because the shape genuinely differs per format: page counts for a PDF, sheet names for a workbook, slide counts for a deck, MIME structure for a message. Nothing in it is the document's text.

---

## Migrations

Migrations are the canonical workflow, and CI applies them to an empty database on every push.

```bash
pnpm db:migrate         # create and apply a migration in development
pnpm db:migrate:deploy  # apply existing migrations (CI, production)
pnpm db:push            # schema straight to the database, for scratch work only
```

The migration CLI reads `DATABASE_URL`, so point it at the same database once when you run it against a container.

---

## Testing against a real database

`TEST_DATABASE_URL` points `pnpm test:db` at a **throwaway** database. These suites create and delete rows, so it must never be `DATABASE_URL`. Unset means they skip and `pnpm test` still passes.

Two things are tested there rather than in unit tests, deliberately — they are properties of the **row**, and a fake would agree with whatever the code did:

- **Expiry ordering** — storage first, the row second, and only if the storage actually went.
- **Quota accounting** — atomicity, and charge-once behaviour across a retried step.

---

## See also

- [[API Reference]] — the routes over these rows
- [[Processing Workflow]] — what writes them
- [[Architecture]] — why the text lives outside the database
