# Troubleshooting

Failure-code reference: [[Processing Workflow]] §6. Configuration reference: [[Configuration]].

---

## Setup and install

### `pnpm install` fails on the Node or pnpm version

Node 22+ and pnpm 11+ are required and **enforced** (`engines` plus `engine-strict`). That is deliberate: an unsupported runtime fails at install with a clear message rather than somewhere confusing later.

### A port is already in use

Every Compose port binds to `127.0.0.1` only. Set `APP_PORT`, `POSTGRES_PORT`, `MINIO_PORT` or `MINIO_CONSOLE_PORT` in `.env`. The addresses used *inside* the compose network are fixed and unaffected.

### The app starts but nothing processes

Uploads are accepted and documents sit at `queued` forever.

Durable runs need a worker. Self-hosted, that is Postgres through `@workflow/world-postgres`, started by `instrumentation.ts`. Check that `WORKFLOW_TARGET_WORLD` and `WORKFLOW_POSTGRES_URL` are set for a self-hosted install — and, conversely, that they are **unset on Vercel**, where the platform supplies the durable backend and setting them starts a worker in a function that does not live long enough to poll.

### The app serves against an un-migrated schema

It should not be able to: Compose starts `app` only after `migrate` exits successfully. If you run the app on the host, run `pnpm db:migrate` yourself.

---

## Processing failures

Every failure message the user sees comes from a fixed table, never from the thrown error. The code tells you what to do:

| Code | What to do |
| --- | --- |
| `unsupported-type` | The format is not supported. The list comes from the format register — see [[Supported Formats]]. |
| `extension-mismatch` | The contents do not match the extension. Magic bytes decide, not the filename. Check the file really is what its name says. |
| `empty-file` | Zero bytes. |
| `too-large` | Over `MAX_UPLOAD_BYTES`. |
| `corrupt-source` | The stored copy no longer matches its upload checksum. Upload again. If it recurs, your storage is returning different bytes than it was given. |
| `missing-upload` | The blob was removed before ingest, or the row is gone. |
| `too-complex` | More messages, parts, nesting or content than this instance will read. **Not retryable** — the same bytes reach the same number. An administrator can raise the limits; see [[Configuration]] §9–10. |
| `empty-container` | A mailbox with bytes in it but no readable messages. |
| `quota` | Today's allowance is spent; it resets at midnight UTC. **Self-hosted installs have no quotas** — if you are seeing this on your own machine, `ANONIFY_PROFILE` is probably `demo`. |
| `internal-state` | Stopped partway and cannot resume. |
| `configuration` | A required environment variable is missing. Needs an administrator, not a retry. |
| `storage` / `database` / `timeout` / `unknown` | Transient. **Retry is offered** for these and only these. |

The retry button appears only for retryable codes, because offering a button that cannot work is worse than offering none.

---

## Detection

### No suggestions at all, or far fewer than expected

Check, in this order:

1. **Is `AI_GATEWAY_API_KEY` set?** Without it the contextual pass is skipped entirely. Pattern detection, manual redaction, rules and export all still work — but names, prose addresses, roles and health facts come from the contextual pass.
2. **Which preset was used?** A narrowed preset changes what is looked for. The editor says which preset the document was analyzed with, and the export report records it. A short list of removals means either a clean document **or** a narrow search.
3. **Check the usage panel.** A run where the contextual pass fell short writes a `document.ai.degraded` event, which the panel reads back and says out loud — a rate limit, an empty balance, a bad key or a malformed response is no longer indistinguishable from "found nothing".
4. **Is the daily spend cap in force?** At 100% of `ANONIFY_AI_DAILY_SPEND_USD` the contextual pass is skipped for the rest of the UTC day, and the document says so.
5. **Is the document not in English?** Detectors and prompts are English-shaped, and the failure is silent — [#43](https://github.com/Anonify-v2-0/Anonify2.0/issues/43).

### The spend cap does not seem to apply

Without `AI_PRICE_INPUT_PER_MTOK` and `AI_PRICE_OUTPUT_PER_MTOK` no spend can be estimated, and so no cap can be enforced. The app says that in the log rather than pretending.

---

## OCR

### The first scanned document takes a long time

Tesseract downloads its model on first use (~2–13 MB depending on `OCR_TESSERACT_MODEL`). Run `pnpm ocr:warm` during setup so the wait lands when waiting is expected.

### Switching `OCR_TESSERACT_MODEL` seems to change nothing

It should: each variant caches in its **own** directory under `TESSERACT_CACHE_PATH`. If the cache path is not writable, check the mount — in a container, point `TESSERACT_CACHE_PATH` at a volume.

### Redactions on a scanned page cover too much

Mistral locates text per **block** — roughly a paragraph — so a redaction covers the whole block. That is deliberate: a proportional slice of a wrapped paragraph would be a rectangle in the wrong place. Switch `OCR_PROVIDER=tesseract` for word-level precision, at the cost of accuracy on difficult scans.

---

## Export

### "The export did not pass verification and was not saved"

This is the gate working. An accepted value was still recoverable from the artifact, so no file was written and no download link was issued. Nothing about your source document changed.

If you can reproduce it on a **synthetic** file, that is a valuable bug report — it means either the exporter missed a place or the verifier and the exporter disagree about normalization. Report it privately first: [[Security Model]] §10.

### The download link stopped working

Download tokens live **five minutes**. Request the export again. A token is also refused if ownership does not match or if the bytes no longer hash to the checksum recorded at export time.

### A batch export finished without some documents

By design: a batch owns decisions, not processing. One document failing leaves the rest exactly where they were, and the batch export delivers everything that succeeded while **naming the ones it could not include and why**.

---

## Retention

### Documents are never deleted

The single most common self-hosting mistake. On Vercel the schedule comes from `vercel.json` — and **nothing outside Vercel reads that file.**

Either run the sweep directly from cron:

```bash
pnpm cleanup
```

or use the opt-in Compose scheduler:

```bash
docker compose --profile scheduler up -d
```

### The scheduler 401s every cycle

`CRON_SECRET` is not set. The container image runs as production, where the cleanup endpoint refuses any request that does not carry it. It says so at startup and on every refusal. `pnpm setup` generates one.

(Outside production the endpoint accepts an unauthenticated sweep, which is why pointing `ANONIFY_URL` at a development server on the host is legitimate and only warns.)

### Extending retention does not push the expiry out as far as expected

By design. The new expiry is computed from **creation**, not from now, and capped at 72 hours — so renewing repeatedly converges on the ceiling rather than walking it forward.

---

## Deployment

### The Vercel deploy fails outright

Two Hobby limits fail the deployment rather than a request: a `maxDuration` over 300s, and a cron entry more frequent than once a day. See [[Deployment]].

### Downloads fail on larger documents

Hobby buffers responses at 4.5 MB. Downloads are streamed for exactly this reason; if you have changed a download route, that is the constraint you tripped.

### The build fails on bundle size

The workflow step function reaches ~228 MB against Hobby's 250 MB uncompressed limit. Adding a dependency that lands in that bundle is the usual cause.

### A large scanned PDF fails late on Vercel

2 GB, one core, 300s per step. The run fails cleanly and the document is marked failed; nothing is corrupted. Lower the upload ceiling in `lib/config.ts` if you would rather refuse those uploads than have them fail late.

---

## Development

### `pnpm test:db` deleted rows I cared about

`TEST_DATABASE_URL` must point at a **throwaway** database. These suites create and delete rows. Unset it and the database-backed suites skip; `pnpm test` still passes.

### A limit I set is being ignored

A malformed batch-concurrency override **throws** rather than being ignored — a limit somebody believes they set and which is not in force is worse than no setting at all. For rate limits, three layers apply, later winning: profile defaults → `ANONIFY_RATE_LIMIT_<NAME>` → the CLI. Run `pnpm rate-limit show` to see what is in force **and from where**.

### Everything worked and then stopped after I regenerated `.env`

If `ENCRYPTION_KEY` changed, every document already stored is permanently unreadable. There is no recovery, by design. `pnpm setup` offers to reuse the existing secrets for exactly this reason.

---

## Still stuck

- Search the [issues](https://github.com/Anonify-v2-0/Anonify2.0/issues?q=is%3Aissue).
- [Open a bug report](https://github.com/Anonify-v2-0/Anonify2.0/issues/new?template=bug_report.yml) — include the failure code, the format, and a **synthetic** file that reproduces it.
- A value that survived an export goes through [private reporting](https://github.com/Anonify-v2-0/Anonify2.0/security) instead. See [[Security Model]].
