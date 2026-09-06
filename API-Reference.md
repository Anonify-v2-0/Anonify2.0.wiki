# API Reference

An index of the HTTP API. The full reference — request bodies, response shapes, every status per route — is [`docs/api.md`](https://github.com/Anonify-v2-0/Anonify2.0/blob/main/docs/api.md).

---

## Auth model

There is no account. Three kinds of authorization appear, each answering a different question:

| Kind | How it is established | What it authorizes |
| --- | --- | --- |
| **Session** | httpOnly cookie carrying a server-issued random id; identity derived in `lib/security/fingerprint.ts` | Ownership of the caller's own documents and batches |
| **Signed token** | HMAC-signed short-lived token from `lib/security/signed-url.ts`, passed as `?token=` | A single download (document artifact or batch archive) |
| **`CRON_SECRET`** | `Authorization: Bearer $CRON_SECRET` header | The cleanup sweep |

A signed token is **necessary but not sufficient** for downloads: the route still re-derives the caller's session, re-checks ownership, and re-hashes the bytes against the checksum recorded at export time. A token for someone else's document is refused; a token whose bytes no longer match is refused.

### Ownership is not probeable

`requireDocument` (`lib/security/access-control.ts`) is the gate every document read passes through. A document that exists but belongs to someone else is reported as **404, not 403** — so an attacker cannot tell "does not exist" from "not yours". A document past `expiresAt` is **410**. No session at all is **401**.

### Error shape

```json
{ "error": "message", "...extra": "..." }
```

A rate-limit refusal adds `retryAfterSeconds`, `resetAt` and `rateLimited: true`, with a `Retry-After` header. Verification or storage failures surface as `500` with a **generic** message; the detail goes to the operator log only.

---

## Status codes, shared by every endpoint

| Status | Meaning |
| --- | --- |
| `200` | Success (default). |
| `201` | A resource was created. |
| `202` | A durable run was started; the work is not done yet. |
| `400` | The request body or params failed validation. |
| `401` | No session, or a missing/invalid/expired download token. |
| `403` | A signed token was valid but does not belong to the caller. |
| `404` | No such resource, **or** a resource that exists but belongs to someone else. |
| `409` | Conflicts with the resource's current state (not ready, already running, not in a batch…). |
| `410` | The document has expired. |
| `413` | The upload exceeds `MAX_UPLOAD_BYTES` (local upload only). |
| `429` | Rate limit or quota refused; carries `retryAfterSeconds`. |
| `500` | Verification failure, storage failure, or an unexpected server error. |
| `503` | A required environment variable or the database is unavailable. |

---

## Documents

| Method | Path | What it does |
| --- | --- | --- |
| `GET` | `/api/documents` | List this session's documents. |
| `POST` | `/api/documents` | Reserve a document row (`status: uploading`) and return the id + pathname to upload to. Applies quota and rate limits **before** any bytes move. |
| `GET` | `/api/documents/:id` | Read one document. |
| `PATCH` | `/api/documents/:id` | Extend retention. Recomputed from creation, capped at 72h. |
| `DELETE` | `/api/documents/:id` | Purge now — source, normalized model, every export, then the row. |
| `GET` | `/api/documents/:id/content` | The decrypted normalized model (pages, spans, geometry). |
| `GET` | `/api/documents/:id/source` | The decrypted source bytes. |
| `GET` | `/api/documents/:id/download` | Serve an export artifact. Requires a signed token **and** ownership **and** a checksum match. |
| `POST` | `/api/documents/:id/retry` | Re-run a failed pipeline. Refused for non-retryable failure codes. |
| `GET` | `/api/documents/:id/usage` | Tokens, duration, estimated cost, and whether the contextual pass was degraded or skipped. |

## Review

| Method | Path | What it does |
| --- | --- | --- |
| `GET` | `/api/documents/:id/redactions` | The review record. |
| `POST` | `/api/documents/:id/redactions` | Create redactions — manual regions, cells, spans. |
| `PATCH` | `/api/documents/:id/redactions` | Change status: `suggested` → `accepted` / `rejected`. |
| `DELETE` | `/api/documents/:id/redactions` | Remove redactions. |
| `POST` | `/api/documents/:id/rules` | A global rule: search the normalized document **server-side** and write one accepted redaction per hit. Never consults a model. |
| `DELETE` | `/api/documents/:id/rules` | Delete a rule and exactly the redactions it created. |

## Processing

| Method | Path | What it does |
| --- | --- | --- |
| `POST` | `/api/documents/:id/process` | Start the durable run. Returns `202` + `runId`. |
| `GET` | `/api/documents/:id/stream` | SSE progress. Indexed frames; pass `startIndex` to resume after a dropped connection. 15-minute duration, cancellable. |

## Export

| Method | Path | What it does |
| --- | --- | --- |
| `POST` | `/api/documents/:id/export` | Build the plan, generate, **verify**, checksum, store, and return a signed short-lived download URL. A value that survived fails here — no file is written and no link is issued. |
| `POST` | `/api/restore` | Reverse a reversible anonymisation method. |

## Batches

| Method | Path | What it does |
| --- | --- | --- |
| `POST` | `/api/batches` | Create a batch and reserve its documents. |
| `GET` | `/api/batches/:id` | Batch state and every document's status. |
| `GET` | `/api/batches/:id/download` | The archive, streamed. |
| `DELETE` | `/api/batches/:id/rules` | Remove a batch-wide decision. |
| `GET` | `/api/batches/:id/export` | The current batch export's state. |
| `POST` | `/api/batches/:id/export` | Start a batch export as a durable run. One step per document; progress on a row. |
| `DELETE` | `/api/batches/:id/export` | Stop a running batch export. |
| `GET` | `/api/batches/:id/export/stream` | SSE progress for the batch export. |

The batch export delivers every document that succeeded and **names the ones it could not include, and why**.

## Upload

| Method | Path | What it does |
| --- | --- | --- |
| `POST` | `/api/upload/token` | A scoped client-upload token, after validating that the path belongs to the caller. Used for browser → Blob uploads. |
| `POST` | `/api/upload/local` | Upload through the server. Used by the `local` and `s3` storage drivers. `413` past `MAX_UPLOAD_BYTES`. |

## System

| Method | Path | What it does |
| --- | --- | --- |
| `GET` | `/api/limits` | The limits in force for this instance and this caller. |
| `GET` | `/api/usage` | Today's consumption against the daily quotas. |
| `GET` | `/api/cron/cleanup` | The expiry sweep. Requires `Authorization: Bearer $CRON_SECRET` in production. |

---

## A typical client flow

```
POST /api/documents            → { id, pathname }
POST /api/upload/token         → scoped token          (browser → Blob)
     PUT to blob storage
POST /api/documents/:id/process → 202 { runId }
GET  /api/documents/:id/stream  → SSE until document.ready
GET  /api/documents/:id/content → the normalized model to render
PATCH /api/documents/:id/redactions  → accept / reject
POST /api/documents/:id/export  → { downloadUrl, reportUrl, checksums }
GET  <downloadUrl>              → the bytes
```

---

## See also

- [[Data Model]] — the rows behind these routes
- [[Architecture]] — why uploads bypass the server, and why processing is durable
- [[Security Model]] — signed tokens, ownership, and the verification gate
