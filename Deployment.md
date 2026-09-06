# Deployment

Three ways to run Anonify. The one thing every one of them has in common: **documents are temporary, which is only true if something is actually deleting them.**

Canonical source for Vercel: [`docs/deploy-vercel.md`](https://github.com/Anonify-v2-0/Anonify2.0/blob/main/docs/deploy-vercel.md).

---

## Which one

| | Docker Compose | Vercel (Hobby) | Node on a host |
| --- | --- | --- | --- |
| External accounts | none | Neon, Vercel Blob, Mistral | your choice |
| Storage | MinIO | Vercel Blob | S3 / MinIO / local disk |
| OCR | Tesseract, local | Mistral | either |
| Durable runs | Postgres + a polling worker | the platform | Postgres + a polling worker |
| Expiry sweep | opt-in `scheduler`, or cron | `vercel.json` cron (once a day on Hobby) | your cron / systemd timer |
| Best for | privacy, evaluation, offline | a public demo | a real self-hosted service |

---

## 1. Docker Compose

```bash
pnpm install
pnpm setup --local
docker compose up -d     # http://localhost:3000
```

Services, ports and credentials are in [[Getting Started]].

The app image is a Next.js standalone build on `node:22-slim` — Debian rather than Alpine, because sharp, `@napi-rs/canvas` and the pdf.js renderer all ship native binaries. The app starts only after `migrate` exits successfully, so a fresh `up` never serves against a schema that has not been applied.

Durable runs live in Postgres through `@workflow/world-postgres`, and `instrumentation.ts` starts the worker that polls for jobs. **Without that worker the install would accept uploads and never process them.**

CI boots this exact stack on every pull request and redacts a document through it — which is how the container's assembly gets checked at all. A missing native library or an unreachable workflow world passes every unit test and fails there.

---

## 2. Vercel, Hobby plan

### What Hobby actually constrains

Five limits matter, and each one touched something in this codebase.

| Limit | Hobby's value | Where it bites |
| --- | --- | --- |
| Function duration | **300s**, default *and* maximum | The SSE progress streams asked for 900s |
| Cron frequency | **once per day**; more often fails the deploy | The expiry sweep asked for every 15 minutes |
| Response body | **4.5 MB** buffered | Every document download and the PDF preview |
| Function bundle | **250 MB** uncompressed | The workflow step function, with OCR, reaches ~228 MB |
| Memory / CPU | **2 GB / 1 vCPU**, not configurable | Tesseract on a multi-page scan |

The first two would have failed the deployment outright. The third fails per request, on any document over 4.5 MB — which is most real ones. The fourth fails the build when it trips. The fifth does not fail at all; it just takes longer than the 300s the step is allowed.

### Services

| Service | Gives you | Variable |
| --- | --- | --- |
| [Neon](https://neon.tech) | Postgres | `DATABASE_URL` — use the **pooled** string |
| Vercel Blob | Document storage | `BLOB_READ_WRITE_TOKEN` |
| [Mistral](https://console.mistral.ai) | OCR | `MISTRAL_API_KEY` |

Create the Blob store from the dashboard: **Storage → Create → Blob**, then connect it to the project. Connecting sets `BLOB_READ_WRITE_TOKEN` for you. `AI_GATEWAY_API_KEY` is optional.

### The two secrets

Both must decode to 32 bytes:

```bash
node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"   # ENCRYPTION_KEY
node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"   # FINGERPRINT_SECRET
```

`instrumentation.ts` parses and length-checks `ENCRYPTION_KEY` at boot and refuses to start on a malformed one, so a bad key **fails the deployment** rather than the first upload.

`CRON_SECRET` gates the expiry sweep so it cannot be triggered from outside. Any long random string, generated the same way.

### Environment variables

Settings → Environment Variables, for Production **and** Preview:

```
DATABASE_URL           postgresql://…            # Neon, pooled
BLOB_READ_WRITE_TOKEN  vercel_blob_rw_…          # set by connecting the store
ENCRYPTION_KEY         <64 hex chars>
FINGERPRINT_SECRET     <64 hex chars>
CRON_SECRET            <random>

OCR_PROVIDER           mistral                   # must be set at BUILD time
MISTRAL_API_KEY        <key>

ANONIFY_PROFILE        demo
AI_GATEWAY_API_KEY     <key>                     # optional
```

Leave `WORKFLOW_TARGET_WORLD` and `WORKFLOW_POSTGRES_URL` **unset**. They select the self-hosted Postgres world and start a polling worker; on Vercel the durable backend is supplied by the platform, and `instrumentation.ts` skips its own startup when they are absent. Setting them here would start a worker in a serverless function that does not live long enough to poll.

### Project settings

- **Build command** — the default `pnpm build`. `postinstall` runs `prisma generate` and copies the PDF worker.
- **Node version** — 22 or later.
- **Fluid compute** — leave enabled. The 300s maximum depends on it; without it Hobby caps at 60s, which is not enough for a scanned PDF.
- **Region** — Hobby runs in one region. Put it near your Neon database; `iad1` is the default for both.

### Migrate, then deploy

Vercel does not run migrations. From your machine, with `DATABASE_URL` pointing at production:

```bash
pnpm db:migrate:deploy
vercel --prod
```

Then confirm the sweep is authorized — it should answer with counts, not a 401:

```bash
curl -H "authorization: Bearer $CRON_SECRET" https://<your-app>/api/cron/cleanup
```

### What changed for Vercel, and why

- **The workflow step function is where the work happens** — and it is the bundle that has to stay under 250 MB.
- **Downloads are streamed, not buffered**, because of the 4.5 MB response limit.
- **Durations and the cron schedule** were brought under the plan's ceilings; a `maxDuration` over the plan's limit fails the deploy ([#53](https://github.com/Anonify-v2-0/Anonify2.0/issues/53)).
- **Storage cannot fall back to the filesystem** on a serverless platform.
- **Set `ANONIFY_PROFILE=demo`** so a public instance runs with the strict quotas and rate limits.

### Known limits of a Hobby deployment

None of these are bugs.

- **Uploads over ~20 MB may not finish processing.** The upload itself is fine — it goes straight to Blob. What is bounded is the *step*: 2 GB, one core, 300s. A large scanned PDF can exhaust that. The run fails cleanly and the document is marked failed; nothing is corrupted.
- **Blob storage is 1 GB on Hobby**, and the app stores the source, the normalized model and each export. The expiry sweep is what keeps that bounded.
- **Workflow runs are retained for 1 day** after completion (7 on Pro). The documents themselves are governed by their own TTL.
- **Hobby includes 50,000 workflow events and 1 GB of workflow data per month.** A document's run makes 11 step calls on the success path at three events each plus retries — roughly 35–40 events per document, so somewhat over a thousand documents a month. Batch exports are their own runs on top.
- **Cold starts are slow** on the step function — ~87 MB with native bindings. The first document after an idle period takes noticeably longer.

---

## 3. Expiry — the part you cannot skip when self-hosting

Documents are temporary, which is only true if something is actually deleting them. On Vercel that is the cron entry in `vercel.json`. **Nothing outside Vercel reads that file.**

(And on Hobby that entry can only fire **once a day** — the plan rejects anything more frequent — so a Hobby deployment wants the same backstop for a different reason.)

### Option A: run the sweep directly

No server and no secret needed, so this suits cron, a systemd timer or Task Scheduler:

```bash
pnpm cleanup     # one pass: mark expired, delete documents, prune rate limits
```

```cron
*/15 * * * *  cd /srv/anonify && pnpm cleanup
```

### Option B: let Compose call the endpoint

```bash
docker compose --profile scheduler up -d
```

Opt-in, because a short-lived local install has little worth sweeping. Tune with `CLEANUP_INTERVAL_SECONDS` (default 900) and `ANONIFY_URL` (default `http://app:3000` — point it at `http://host.docker.internal:3000` if the app runs on the host).

> **Set `CRON_SECRET` before you do.** The container image runs as production, where the cleanup endpoint refuses any request that does not carry it. Without one, the scheduler starts, 401s every cycle, and documents outlive their retention window. It says so — once at startup and again on every refusal — rather than logging a status code nobody reads.

It is a warning rather than a hard failure because pointing `ANONIFY_URL` at a development server on the host is legitimate: that server has no secret of its own, and the endpoint accepts an unauthenticated sweep outside production.

Whichever you choose, the sweep deletes the source, the normalized model, every export and the database row — and is **idempotent**, so a failed run is retried rather than leaving bytes nothing is tracking.

---

## 4. Before you expose it to other people

- Set `ANONIFY_PROFILE=demo`, or set the quotas explicitly. A self-hosted profile has **no daily quotas** — appropriate on a laptop, not on a shared URL.
- Review the rate limits: `pnpm rate-limit show`.
- Set `ANONIFY_AI_DAILY_SPEND_USD` together with `AI_PRICE_*`, or the cap cannot be computed.
- Confirm the expiry sweep actually runs, with the `curl` above.
- Do not reuse the Compose development credentials anywhere reachable from outside your machine.

See [[Configuration]] for every knob.

---

## See also

- [[Getting Started]] · [[Configuration]] · [[Troubleshooting]] · [[Security Model]]
