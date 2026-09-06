# Configuration

Every backend is chosen by configuration and inferred when unset, so a fresh clone works before anything is decided. `pnpm setup` writes all of this for you; this page is the reference.

The exhaustive list, with comments, is [`.env.example`](https://github.com/Anonify-v2-0/Anonify2.0/blob/main/.env.example) in the repository.

---

## 1. Profiles

`ANONIFY_PROFILE` selects a whole set of defaults at once.

| Profile | Meant for | Quotas | Rate limits |
| --- | --- | --- | --- |
| `self-hosted` *(default)* | your own machine or your own server | **none** | permissive |
| `demo` | a shared, anonymous, public instance | small | strict |

A self-hosted install has **no daily quotas**. There is nobody to ration against, and a quota here is indistinguishable from the software being broken — it arrives as "processing failed" on a spreadsheet that is in no way unusual.

---

## 2. Backends

| | Options | Default |
| --- | --- | --- |
| `DATABASE_DRIVER` | `postgres`, `neon` | Inferred from the connection string |
| `STORAGE_DRIVER` | `s3`, `vercel-blob`, `local` | Inferred from what is configured |
| `OCR_PROVIDER` | `tesseract`, `mistral` | `tesseract` — local, no account |
| `ANONIFY_PROFILE` | `self-hosted`, `demo` | `self-hosted` |

Reads pick their driver **from the stored key** rather than the current setting, so changing backends does not orphan documents that are already stored.

### Storage variables

| Variable | Driver | Notes |
| --- | --- | --- |
| `S3_ENDPOINT`, `S3_BUCKET`, `S3_ACCESS_KEY_ID`, `S3_SECRET_ACCESS_KEY`, `S3_REGION` | `s3` | MinIO or any S3-compatible service |
| `BLOB_READ_WRITE_TOKEN` | `vercel-blob` | The browser uploads directly to it |
| *(none)* | `local` | Files land in `.anonify-storage/` |

`local` is the fallback with nothing configured. It cannot be used on Vercel — see [[Deployment]].

---

## 3. Secrets

| Variable | What it does |
| --- | --- |
| `ENCRYPTION_KEY` | Wraps the per-document data keys. **Rotating it makes everything already stored permanently unreadable.** |
| `FINGERPRINT_SECRET` | HMAC key for the coarsened identity used by quotas and rate limits. |
| `CRON_SECRET` | Gates the expiry sweep endpoint in production. |

`pnpm setup` generates all three and offers to reuse the ones already present.

---

## 4. OCR — the engine *and* the model

Choosing the engine and choosing the model it reads with are separate decisions, and both are configuration. Every value below is checked against a fixed list when it is read, because these end up in a compose file, where free text turns a typo into a container that builds, starts, accepts an upload and then fails on the first scanned page.

| Variable | Options | Default |
| --- | --- | --- |
| `OCR_PROVIDER` | `tesseract`, `mistral` | `tesseract` |
| `OCR_TESSERACT_MODEL` | `fast` (~2 MB), `standard` (~3 MB), `best` (~13 MB) | `standard` |
| `OCR_TESSERACT_LANGUAGE` | `eng`, `deu`, `fra`, `spa`, `ita`, `por`, `nld`, `pol`, `rus`, `tur`, `ara`, `hin`, `jpn`, `kor`, `chi_sim` — join with `+` | `eng` |
| `MISTRAL_OCR_MODEL` | `mistral-ocr-latest`, `mistral-ocr-2505` | `mistral-ocr-latest` |
| `TESSERACT_CACHE_PATH` | any path | `.cache/tesseract` |

`fast` trades accuracy on poor scans for speed and size; `best` is the float model and is the one to reach for when a scan is genuinely difficult. Each variant caches in its own directory under `TESSERACT_CACHE_PATH`, so switching actually switches rather than continuing to read with the model already on disk.

Only languages present in **every** variant are listed, so changing the variant can never leave you without the data for the language you chose.

### Which engine to choose

Tesseract locates text per **word**, Mistral per **block** — roughly a paragraph. Both are real geometry, but a redaction over a block covers the whole block, because a proportional slice of a wrapped paragraph would be a rectangle in the wrong place.

- **Mistral** reads difficult scans better.
- **Tesseract** redacts more precisely and needs no account.

> **Note:** *detection* is still English-shaped ([#43](https://github.com/Anonify-v2-0/Anonify2.0/issues/43)). Choosing a language model makes the page **readable**, which is the half that has to work first.

---

## 5. AI detection, model and cost

The contextual pass is optional and off without `AI_GATEWAY_API_KEY`.

| Variable | What it does | Default |
| --- | --- | --- |
| `AI_GATEWAY_API_KEY` | Enables the contextual model pass. Without it, pattern detection, manual redaction, global rules and export all still work. | unset (pass skipped) |
| `AI_MODEL` | The model the gateway routes to. | `anthropic/claude-haiku-4.5` — small, fast, vision-capable |
| `AI_PRICE_INPUT_PER_MTOK` | USD per million input tokens. Turns recorded token counts into an estimated cost in the UI. | unset |
| `AI_PRICE_OUTPUT_PER_MTOK` | USD per million output tokens, same purpose. | unset |

Prices change and differ per account, so they are not hardcoded. Leave `AI_PRICE_*` unset and the UI reports tokens and duration only, never a dollar figure. Set them and the run report shows an estimated cost alongside the token count.

---

## 6. External service limits — pacing what *you* call

Two of the services this app depends on belong to somebody else. Mistral meters OCR requests per second; the AI Gateway meters **spend** — a credit balance, not a requests-per-minute number — with the model provider behind it still free to return a 429 of its own. Neither ceiling is yours to raise, and the only thing you control is how hard this instance pushes at it.

This is the opposite direction from the rate limits in §7. Those ration callers arriving *here*, and being refused is the answer. These pace this instance arriving somewhere *else*, where refusing is not an option — the document is already uploaded — so a request that arrives too early **waits** instead.

| Variable | What it bounds | Default |
| --- | --- | --- |
| `ANONIFY_AI_CONCURRENCY` | Gateway calls in flight, across every document | `4` |
| `ANONIFY_AI_REQUESTS_PER_MINUTE` | Sustained gateway rate; `0` paces nothing | `0` |
| `ANONIFY_AI_MAX_ATTEMPTS` | Tries per call before it is given up | `4` |
| `ANONIFY_OCR_CONCURRENCY` | Hosted-OCR requests in flight | `2` |
| `ANONIFY_OCR_REQUESTS_PER_MINUTE` | Sustained hosted-OCR rate | `60` |
| `ANONIFY_OCR_MAX_ATTEMPTS` | Tries per page before the step fails | `4` |
| `ANONIFY_AI_DAILY_SPEND_USD` | USD per UTC day; `0` is no cap | `0` |

The OCR pair applies only to a hosted engine — Tesseract runs on your machine and answers to no limit.

Unlike every other limit on this page these are **not per-profile**: they describe someone else's service, and an account's ceiling is the same whether a shared demo or a laptop is calling it.

### Pacing and retrying are not the same thing

- **Pacing** holds a request back until the bucket can afford it, so a limit you know about is never hit.
- **Retrying** handles the one you did not: a `429`, a `5xx` or a timeout is tried again with jitter, honouring `Retry-After`. A `401`, `402` or `403` is **not** retried at all, because no number of tries fixes a bad key or an empty balance.

### The spend cap

`ANONIFY_AI_DAILY_SPEND_USD` is the gateway's real ceiling, estimated from the token counts already recorded on every call and the `AI_PRICE_*` rates.

- At **80%** the gateway drops to one call at a time.
- At **100%** the contextual pass is skipped for the rest of the day — pattern detection, manual redaction, rules and export all carry on, and the document **says so** in its usage panel rather than looking finished.

Without `AI_PRICE_*` no spend can be estimated, and the app says that in the log rather than pretending to enforce a cap it cannot compute.

---

## 7. Rate limits — rationing callers arriving here

Defaults differ by profile — the shared demo is strict, a self-hosted install is not — and can be changed without touching source:

```bash
pnpm rate-limit show                            # what is in force, and from where
pnpm rate-limit set --requests 500 --window 60  # all limits
pnpm rate-limit set upload --requests 20 --window 60
pnpm rate-limit reset
```

Three layers, later winning:

```
profile defaults  →  ANONIFY_RATE_LIMIT_<NAME>=100/60  →  the CLI
```

The CLI writes to the database and takes effect **without a restart**.

---

## 8. Daily quotas

Separate from rate limits, and counted **per identity per UTC day**: pages, cells, images and uploads. They exist so one anonymous visitor cannot spend the shared demo's whole budget.

```bash
ANONIFY_QUOTA_XLSX_CELLS=500000   # 0, or unset on self-hosted, means unlimited
ANONIFY_QUOTA_PDF_PAGES=200
ANONIFY_QUOTA_DOCX_PAGES=200
ANONIFY_QUOTA_TEXT_PAGES=400
ANONIFY_QUOTA_PPTX_SLIDES=200
ANONIFY_QUOTA_EMAIL_KILOBYTES=4096
ANONIFY_QUOTA_IMAGES=100
ANONIFY_QUOTA_UPLOADS=200
```

### Demo defaults

| Quota | Demo default | Unit |
| --- | --- | --- |
| `ANONIFY_QUOTA_PDF_PAGES` | 10 | pages |
| `ANONIFY_QUOTA_DOCX_PAGES` | 10 | pages |
| `ANONIFY_QUOTA_XLSX_CELLS` | 10,000 | filled cells |
| `ANONIFY_QUOTA_IMAGES` | 3 | images |
| `ANONIFY_QUOTA_TEXT_PAGES` | 40 | pages of extracted text |
| `ANONIFY_QUOTA_EMAIL_KILOBYTES` | 512 | KiB of decoded text |
| `ANONIFY_QUOTA_PPTX_SLIDES` | 20 | slides |
| `ANONIFY_QUOTA_UPLOADS` | 20 | uploads |

The self-hosted profile sets every one of these to `0` (unlimited). The values come from `lib/security/quota-config.ts`, and `pnpm setup` reads them straight from there when it prints what it will enforce.

### The units are not all the same shape, because the work is not

| Quota | Unit | Formats |
| --- | --- | --- |
| `PDF_PAGES` / `DOCX_PAGES` | pages | PDF, DOCX |
| `XLSX_CELLS` | filled cells | XLSX, CSV, TSV |
| `TEXT_PAGES` | pages of extracted text | TXT, RTF |
| `PPTX_SLIDES` | slides | PPTX |
| `EMAIL_KILOBYTES` | KiB of decoded text: headers, every body, every nested message | EML, and every message out of an MBOX |
| `IMAGES` / `UPLOADS` | one each | all |

An email is charged by the text it actually decoded rather than as a page, because counting it as a page would charge a one-line reply the same as a forwarded thread. A deck is charged by its slides; its notes, layouts and masters are processed with the slide they belong to.

Spreadsheet cells are counted as cells that **hold something**, not as the area of the used range — a sheet with three filled columns and one stray value out in column AN is charged for what it contains, not for the blanks between.

---

## 9. Email parser limits

A message additionally has parser limits of its own — MIME depth, part count, decoded text, header size, attachment count, nesting — which are independent of the upload ceiling **on purpose**. Raising the size a file may be must never be the same decision as allowing unlimited complexity.

The full list is in [`.env.example`](https://github.com/Anonify-v2-0/Anonify2.0/blob/main/.env.example).

---

## 10. Mailbox expansion limits

A mailbox is charged nothing of its own, because it is never extracted: it *expands*, and each message it produces costs exactly what the same `.eml` would have cost uploaded on its own. What it has instead is bounds on the expansion, since one upload becoming nine hundred documents is the amplification these exist for.

| Limit | Demo | Self-hosted | Bounds |
| --- | --- | --- | --- |
| `ANONIFY_MBOX_MAX_MESSAGES` | `200` | `1000` | documents one mailbox may produce |
| `ANONIFY_MBOX_MAX_TOTAL_BYTES` | `32MB` | `64MB` | content across every message |
| `ANONIFY_MBOX_MAX_MESSAGE_BYTES` | `12MB` | `25MB` | the largest single message |
| `ANONIFY_MBOX_MAX_DEPTH` | `2` | `2` | a mailbox reached through a mailbox |

`MAX_MESSAGES` is its own number rather than `ANONIFY_BATCH_MAX_FILES` — that one is how many files a person may drag in at once, and a mailbox is one file — but it is **floored at it**, so a mailbox can never produce a smaller batch than the same person could have assembled by hand.

---

## 11. Batch concurrency

| Setting | Env | Demo | Self-hosted | What it bounds |
| --- | --- | --- | --- | --- |
| `maxFiles` | `ANONIFY_BATCH_MAX_FILES` | 20 | 50 | documents in one batch |
| `processing` | `ANONIFY_BATCH_PROCESSING` | 3 | 6 | one owner's documents processing at once |
| `exporting` | `ANONIFY_BATCH_EXPORTING` | 2 | 4 | documents exported at once inside one batch export |

Defaults come from the deployment profile and an environment variable overrides them, the way rate limits and quotas already do. **A malformed override throws** rather than being ignored — a limit somebody believes they set and which is not in force is worse than no setting at all.

---

## 12. Sizes are written as sizes

Every size on this page — mailbox limits, the email parser's, expansion's — is written as `32MB`, `512KB`, `1.5GB`, not as a byte count. Units are powers of two, so `1KB` is 1024 bytes and `MB` and `MiB` mean the same thing, which is what `ls -h` and `docker --memory` already do. A plain number is still read as bytes, so an existing `.env` keeps working. `pnpm setup` asks for them in the same units and writes back what it would have shown.

---

## 13. Other

| Variable | What it does |
| --- | --- |
| `TEST_DATABASE_URL` | Points `pnpm test:db` at a **throwaway** database. These suites create and delete rows, so it must never be `DATABASE_URL`. Unset means the database-backed suites skip and `pnpm test` still passes. |
| `MAX_UPLOAD_BYTES` | The upload ceiling. Exceeding it is the `too-large` failure code. |
| `CLEANUP_INTERVAL_SECONDS` | The Compose scheduler's period. Default `900`. |
| `ANONIFY_URL` | Where the Compose scheduler calls. Default `http://app:3000`. |
| `APP_PORT`, `POSTGRES_PORT`, `MINIO_PORT`, `MINIO_CONSOLE_PORT` | Host-side Compose ports. |

---

## See also

- [[Getting Started]] — the setup wizard that writes all of this
- [[Deployment]] — Vercel and self-hosted specifics
- [[Security Model]] — what the secrets protect
