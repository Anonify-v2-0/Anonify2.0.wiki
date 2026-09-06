# Contributing

The project is meant to be cloned, read and changed. Canonical source: [`CONTRIBUTING.md`](https://github.com/Anonify-v2-0/Anonify2.0/blob/main/CONTRIBUTING.md).

---

## 1. What we are building

> **The value you accepted is not in the file you downloaded.**

A tool that draws a black rectangle over live text is not a redaction tool. It is an expensive screenshot with a lie attached, and people have leaked real information believing otherwise.

### The invariants

Not preferences. A change that breaks one will not be merged, however good the rest of it is.

| # | Invariant |
| --- | --- |
| 1 | **The source file is never mutated.** A bad redaction must be a bad *export*, never a lost document. |
| 2 | **Only `status === "accepted"` reaches the exporter.** There is no code path where a detector's output is applied on its own. |
| 3 | **Redaction removes; it never covers.** No overlay, no white text, no deletable annotation. |
| 4 | **Every export is verified before delivery.** Re-open, read adversarially, refuse if an accepted value survived. |
| 5 | **A model's output is located, never trusted.** Find the text in the source ourselves; discard what cannot be located. |
| 6 | **Nothing logs document content.** Ids, stages, durations, error categories. |
| 7 | **SHA-256 is not encryption.** Integrity and HMAC only. |
| 8 | **Keys are random.** Never derived from anything an attacker controls. |

Found a way to violate one that the tests do not catch? That is a **security issue and a welcome contribution** — report it privately first ([[Security Model]]), ideally with a failing test.

---

## 2. Design positions

Things people reasonably ask for that we are deliberately not doing.

**No accounts, no auth.** This repo is meant to be cloned and run on your own machine, against your own database and storage. There is no login because there is nobody else on your instance. The hosted demo is anonymous by design: a session cookie is the identity, appropriate for a temporary demo and inappropriate for a multi-tenant product — which is fine, because it is not one. If you need multi-user with real identities, **fork it**: ownership already flows through one function (`requireDocument`), so swapping the identity source is a small change. We are not carrying that complexity in the main line.

**No telemetry that leaves the machine.** Usage counters are local rows in your own database. Nothing phones home.

**No vendor lock-in that breaks local dev.** Vercel Blob, Neon and the AI Gateway are the *deployed* defaults, not requirements. A clone runs against local Postgres, local MinIO and local Tesseract with no account anywhere, and CI proves it on every pull request by booting that stack and redacting a document through it. **If you find a code path that only works on Vercel, that is a bug — report it as one.**

---

## 3. Setup

```bash
pnpm setup                                  # writes .env, generates the two required secrets
docker compose up -d postgres minio minio-init
pnpm db:migrate
pnpm dev
```

To run the whole thing in containers instead, `docker compose up -d` and skip the rest. `pnpm setup --local --defaults --yes` answers everything with defaults, which is what a scripted install or a Dockerfile wants.

Two things about `pnpm setup` worth knowing if you touch it:

- Every default it prints comes from the code that enforces it — `defaultsFor`, `DEFAULT_EML_LIMITS`, `DEFAULT_EXPANSION_LIMITS` — rather than being copied into the script, so a number shown during setup and a number in force cannot disagree. **If you add a limit, export its defaults and its `envName` and the script picks it up.** A setup script that lies about the defaults is worse than none.
- Re-running it offers to reuse the existing secrets, because `ENCRYPTION_KEY` is not a password to be rotated casually.

`AI_GATEWAY_API_KEY` is genuinely optional — without it the contextual pass is skipped and deterministic detectors, manual redaction and export all still work. That is a reasonable way to develop the UI, and the only way CI runs.

---

## 4. Before you push

```bash
pnpm lint && pnpm typecheck && pnpm test && pnpm build
```

CI runs these four in parallel, plus a migration check, a **Database tests** job with a real Postgres, and a **Compose stack** job that builds the images and runs `pnpm smoke` against them. They must pass.

If you touched cleanup, quotas or anything that writes to the database, run the database suites too. They need a **throwaway** Postgres — never your working one, because they create and delete rows:

```bash
export TEST_DATABASE_URL=postgresql://anonify:anonify@localhost:5432/anonify_test

# The migration CLI reads DATABASE_URL, so point it at the same database once.
DATABASE_URL="$TEST_DATABASE_URL" pnpm db:migrate:deploy
pnpm test:db
```

---

## 5. Where things live

Read the doc that covers your area first — most of these decisions have a reason, and the reason is usually written down.

| Area | Doc | Wiki |
| --- | --- | --- |
| The four-layer separation | `docs/architecture.md` | [[Architecture]] |
| The durable pipeline | `docs/workflow.md` | [[Processing Workflow]] |
| Detection order and cost | `docs/ai-engine.md` | [[Redaction Engine]] |
| Why each format is shaped the way it is | `docs/pipelines.md` | [[Supported Formats]] |
| The HTTP surface | `docs/api.md` | [[API Reference]] |
| The schema | `docs/data-model.md` | [[Data Model]] |
| Redux store, undo, selectors, hooks | `docs/client-state.md` | — |
| The component tree | `docs/editor.md` | — |
| Signed tokens, report verification, preset enforcement | `docs/security-internals.md` | [[Security Model]] |
| Storage drivers and the blob key layout | `docs/storage.md` | — |
| Failure classification | `docs/failure-codes.md` | [[Processing Workflow]] |
| The visual language | `DESIGN.md` | — |

---

## 6. Style

- **Comments explain why, not what.** The code says what it does. A comment earns its place by recording a decision, a constraint, or a trap — several comments in this codebase exist because a test caught a real bug and the next person deserves to know.
- **Match the surrounding code.** It is consistent; keep it that way.
- **Keep processing logic out of React.** Nothing in `lib/` imports a component, which is why the same code runs in a workflow step, a route handler, and a test against a real file.
- **Prefer a simple implementation** until a measurement says otherwise.

---

## 7. Tests

A change to redaction behaviour needs a test that **reads the produced artifact**, not one that asserts a function was called. The pattern is in `tests/security.test.ts`: build a real file, redact it, then try to get the value back out.

Three bugs in this codebase were found by tests written that way, and none would have been caught by mocking:

- sharp silently ignoring a second `resize`, so pixelation kept full detail;
- undo snapshots aliasing an Immer draft, so undo restored what it was meant to replace;
- pdf.js detaching a buffer, so the next reader got nothing.

More: [[Testing and Benchmarks]].

---

## 8. Commits and PRs

- **Explain *why* in the commit body.** What changed is in the diff.
- **One concern per PR.**
- If you found a bug while doing something else, **say so in the PR** — that is the most valuable sentence in most changelogs.

Issue templates: [bug report](https://github.com/Anonify-v2-0/Anonify2.0/issues/new?template=bug_report.yml) · [feature request](https://github.com/Anonify-v2-0/Anonify2.0/issues/new?template=feature_request.yml). Community expectations: [`CODE_OF_CONDUCT.md`](https://github.com/Anonify-v2-0/Anonify2.0/blob/main/CODE_OF_CONDUCT.md).

---

## 9. The standing ask

**Benchmark it.** The architecture claims that deterministic detection plus a narrow model pass costs far fewer tokens than sending documents to a model, at comparable quality. **Nobody has measured that, and it could be wrong.** See [[Testing and Benchmarks]] and [#55](https://github.com/Anonify-v2-0/Anonify2.0/issues/55).

---

## See also

- [[Good First Issues]] · [[Roadmap]] · [[Security Model]] · [[Glossary]]
