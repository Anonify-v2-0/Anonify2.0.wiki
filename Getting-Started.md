# Getting Started

Two supported setups. `pnpm setup` asks which you want and writes a working `.env`; everything on this page is what it does, in case you would rather do it by hand.

**Prerequisites:** Node 22+, pnpm 11+. Docker for the fully-local path.

Node and pnpm versions are enforced (`engines` plus `engine-strict`), so an unsupported runtime fails at install with a clear message rather than somewhere confusing later.

---

## 1. The short version

```bash
git clone https://github.com/Anonify-v2-0/Anonify2.0.git && cd Anonify2.0
pnpm install
pnpm setup
```

`pnpm setup` asks five things:

1. **How to run it** — fully local, or demo-compatible.
2. **Who can reach it** — just you, or public and shared.
3. **Which services** — Postgres/MinIO/Tesseract, or Neon/Vercel Blob/Mistral.
4. **What the limits should be** — quotas, rate limits, email parser limits, attachment and mailbox expansion.
5. **Whether to keep the secrets already in `.env`.**

The middle two are the ones worth slowing down for.

*Who can reach it* is a separate question from which services you use, because they are separate facts — a self-hosted instance on Neon is still your instance and gets your allowances. Answer "just me" and there are **no daily quotas at all**; answer "public and shared" and one visitor's workbook stops being everyone's budget.

Every default it prints is read from the code that enforces it, so what you see is what is in force. Everything you leave alone is written into `.env` as a commented line — so the file says what the default is rather than leaving it to be discovered.

Sizes are asked for and written **as sizes** — `32MB`, `512KB`, `1.5GB` — never as byte counts. Nobody types `33554432` correctly, and the way that goes wrong is not a rejected answer but a plausible number off by a factor of a thousand, quietly in force. A plain number is still read as bytes, so an existing `.env` keeps working.

### Scripted / non-interactive

```bash
pnpm setup --local --defaults --yes   # no questions: local, profile defaults
pnpm setup --public                   # a shared instance: strict limits
pnpm setup --demo                     # the hosted demo's services
pnpm setup --help                     # every flag
```

Re-running it is safe. It backs up the previous `.env` and offers to reuse the secrets already in it — which matters more than it sounds. Documents are sealed with per-document keys wrapped by `ENCRYPTION_KEY`; a new one does not reset anything, it makes **everything already stored permanently unreadable**.

---

## 2. Fully local — nothing leaves your machine

Postgres and MinIO run in Docker, OCR runs through Tesseract, and no external service is involved at any point.

```bash
pnpm install
pnpm setup --local      # generates the secrets
docker compose up -d    # Postgres, MinIO, migrations, then Anonify itself
                        # http://localhost:3000
```

`docker compose up -d` runs the whole application. The app image is built from this repo, the schema is applied before the app starts, and nothing needs to be installed on the host beyond Docker itself — `pnpm install` and `pnpm setup` are there to write `.env`, which is where the encryption key and the fingerprint secret come from.

### What Compose starts

| Service | Port | Credentials | Purpose |
| --- | --- | --- | --- |
| `app` | 3000 | — | Anonify, built from this repo |
| Postgres 17 | 5432 | `anonify` / `anonify` | The database, in place of Neon |
| MinIO | 9000 (API), 9001 (console) | `anonify` / `anonify-dev-secret` | S3-compatible storage, in place of Vercel Blob |
| `minio-init` | — | — | Creates the `anonify` bucket, then exits |
| `migrate` | — | — | Applies migrations and the workflow schema, then exits |
| `scheduler` | — | — | Opt-in expiry sweep — see [[Deployment]] |

Every published port binds to `127.0.0.1` only, and data lives in named volumes across restarts. **The credentials are development defaults — do not reuse them anywhere reachable from outside your machine.**

Port already taken? Set `APP_PORT`, `POSTGRES_PORT`, `MINIO_PORT` or `MINIO_CONSOLE_PORT` in `.env`. The addresses used *inside* the compose network are fixed and unaffected.

The app starts only after `migrate` exits successfully, so a fresh `up` never serves against a schema that has not been applied. The image is a Next.js standalone build on `node:22-slim` — Debian rather than Alpine, because sharp, `@napi-rs/canvas` and the pdf.js renderer all ship native binaries.

Durable runs need somewhere to live. On Vercel that is provided; in the container it is Postgres, through `@workflow/world-postgres`, and `instrumentation.ts` starts the worker that polls for jobs. Without that worker a self-hosted install would accept uploads and never process them.

### Developing with the app on the host

Start only the dependencies so port 3000 stays free:

```bash
docker compose up -d postgres minio minio-init
pnpm db:migrate         # apply the schema
pnpm ocr:warm           # optional: fetch the OCR model now rather than later
pnpm dev                # http://localhost:3000
```

### The resulting `.env`

```env
ANONIFY_PROFILE=self-hosted
DATABASE_URL=postgresql://anonify:anonify@localhost:5432/anonify
DATABASE_DRIVER=postgres
STORAGE_DRIVER=s3
S3_ENDPOINT=http://localhost:9000
S3_BUCKET=anonify
S3_ACCESS_KEY_ID=anonify
S3_SECRET_ACCESS_KEY=anonify-dev-secret
OCR_PROVIDER=tesseract
ENCRYPTION_KEY=...       # generated by pnpm setup
FINGERPRINT_SECRET=...   # generated by pnpm setup
```

### Without even Docker

Leave `STORAGE_DRIVER` unset and uploads go to `.anonify-storage/` on disk. You still need a Postgres somewhere, because the redaction record lives in it.

---

## 3. Demo-compatible — the same services as the hosted demo

```bash
pnpm install
pnpm setup --demo
# fill in the three keys it lists
pnpm db:migrate
pnpm dev
```

| Variable | Service | Needed for |
| --- | --- | --- |
| `DATABASE_URL` | [Neon](https://neon.tech) | The database. Use the pooled string. |
| `BLOB_READ_WRITE_TOKEN` | Vercel Blob | Storage. The browser uploads directly to it. |
| `MISTRAL_API_KEY` | [Mistral](https://console.mistral.ai) | OCR for scanned documents. |
| `AI_GATEWAY_API_KEY` | Vercel AI Gateway | Optional — the contextual detection pass. |
| `CRON_SECRET` | your host | Gates the expiry sweep. |

`ANONIFY_PROFILE=demo` selects the restrictive rate limits the shared demo runs with.

---

## 4. AI detection is optional

With no `AI_GATEWAY_API_KEY`, pattern detection, manual redaction, global rules and export all work; only the contextual model pass is skipped. See [[Redaction Engine]].

---

## 5. OCR, the first time

Tesseract downloads a ~5 MB English model the first time it reads a scanned document, cached in `.cache/tesseract` (gitignored). `pnpm ocr:warm` fetches it during setup instead, so the wait lands at a moment when waiting is expected.

Set `TESSERACT_CACHE_PATH` to a mounted volume if you run the app in a container.

Which engine and which model are separate decisions, and both are configuration — see [[Configuration]].

---

## 6. Commands

```bash
pnpm setup             # choose a setup, set the limits, write .env
pnpm setup --help      # its flags, for a scripted install
pnpm dev               # development server
pnpm build             # production build
pnpm test              # unit and adversarial suites
pnpm test:db           # the Postgres-backed suites (needs TEST_DATABASE_URL)
pnpm typecheck         # next typegen && tsc --noEmit
pnpm lint              # eslint
pnpm db:migrate        # create and apply a migration
pnpm db:migrate:deploy # apply existing migrations
pnpm db:push           # schema straight to the database, scratch work only
pnpm rate-limit show   # inspect the limits in force
pnpm ocr:warm          # pre-download the Tesseract model
pnpm cleanup           # run the expiry sweep once
pnpm smoke             # every format, against a running instance
pnpm smoke --only=eml  # or one of them
pnpm bench             # extraction and export, timed over large documents
```

---

## 7. First redaction, end to end

1. Open `http://localhost:3000`.
2. Drag in a file — or several, which become a **batch** with one review pass and one archive at the end.
3. Pick a **preset**. It changes *what is looked for* and nothing else. See [[Redaction Presets]].
4. Wait for processing. Progress streams; a closed tab does not cancel it.
5. **Review.** Accept or reject each suggestion, click a word, drag a region, redact a cell/row/column, or apply a rule everywhere. Nothing is removed that you did not accept.
6. **Export.** The artifact is re-opened and read adversarially before it is delivered. Beside it you get an **export report**: what was removed by category and count, how each removal was applied, what you rejected or never decided, and both checksums.
7. Download. The link is signed, short-lived and checksum-verified.

Documents expire (1h / 6h / 24h / 3 days) and a scheduled sweep deletes the source, the normalized model, every export and the row. If you self-host, **you have to run that sweep** — see [[Deployment]].

---

## Next

- [[Configuration]] — every knob, and what it defaults to
- [[Supported Formats]] — what each format's redaction actually does
- [[Troubleshooting]] — when something goes wrong
