# Security Model

> **The value you accepted is not in the file you downloaded.**

That is the entire product. Everything else — the editor, the model, the streaming, the design — exists to make that sentence true and to make it **checkable by someone who does not trust us**.

Canonical sources: [`SECURITY.md`](https://github.com/Anonify-v2-0/Anonify2.0/blob/main/SECURITY.md) (policy), [`docs/security-internals.md`](https://github.com/Anonify-v2-0/Anonify2.0/blob/main/docs/security-internals.md) (mechanisms).

---

## 1. The eight invariants

These are not preferences. A change that breaks one will not be merged, however good the rest of it is.

| # | Invariant | Why |
| --- | --- | --- |
| 1 | **The source file is never mutated.** | A bad redaction must be a bad *export*, never a lost document. |
| 2 | **Only `status === "accepted"` reaches the exporter.** | Detection proposes. A person decides. There is no code path where a detector's output is applied on its own. |
| 3 | **Redaction removes; it never covers.** | No overlay, no white text, no annotation that can be deleted. |
| 4 | **Every export is verified before delivery.** | Re-open the artifact, read it adversarially, refuse it if an accepted value survived. |
| 5 | **A model's output is located, never trusted.** | It returns text it claims to have seen; we find that text in the source ourselves and discard what we cannot locate. |
| 6 | **Nothing logs document content.** | Not prompts, not extracted text, not OCR output, not keys. Ids, stages, durations, error categories. |
| 7 | **SHA-256 is not encryption.** | It is used for integrity and HMAC. Encryption is AES-256-GCM with random keys. |
| 8 | **Keys are random.** | Never derived from an IP, a MAC, browser behaviour, or anything else an attacker controls. |

If you find a way to violate one of these that the tests do not catch, that is a **security issue and a welcome contribution**.

---

## 2. Encryption at rest

Envelope encryption everywhere bytes are stored. Every document gets its **own random 256-bit data key**, sealed under the server-held `ENCRYPTION_KEY`. Source, normalized model and every export are AES-256-GCM under that key.

GCM means tampering is **detected** rather than silently decrypted into garbage. `assertMasterKey` fails on the way up rather than at the first read, so a misconfigured instance does not accept uploads it cannot later open.

SHA-256 appears in exactly three places, all of them hashing: integrity checksums, identity derivation, and download-token signing (HMAC).

> Rotating `ENCRYPTION_KEY` does not reset anything — it makes **everything already stored permanently unreadable.** `pnpm setup` offers to reuse the existing key for that reason.

---

## 3. Identity and ownership

No accounts. A server-issued random session id in an httpOnly cookie, split into three derived keys:

| Key | Derived from | Answers |
| --- | --- | --- |
| `ownerKey` | session id | "Is this document yours?" |
| `quotaKey` | session id + coarsened IP | "Have you used your daily allowance?" |
| `networkKey` | coarsened IP | "Are you hammering this endpoint?" |

Addresses are coarsened to /24 and /48 **before** hashing, and only salted hashes are stored. No browser fingerprinting, and no MAC addresses — a browser cannot expose one, and a design that assumes otherwise is both insecure and simply wrong.

`requireDocument` (`lib/security/access-control.ts`) is the gate every document read passes through:

| Situation | Status |
| --- | --- |
| No session | `401` |
| Exists but belongs to someone else | **`404`**, not `403` — ownership is not probeable by id |
| Past `expiresAt` | `410` |

---

## 4. Signed download tokens

A stored artifact is **never** exposed by its storage URL. A download is authorized by a token naming the document, the artifact and an expiry, signed server-side with `FINGERPRINT_SECRET`.

- **TTL is 300 seconds.** A token lives five minutes from minting; the verifier rejects anything whose `expiresAt` has passed.
- **Necessary but not sufficient.** The route still re-derives the caller's session, re-checks ownership, and re-hashes the bytes against the checksum recorded at export time.
- **Timing-safe comparison.** The signature check re-derives the expected signature and uses `timingSafeEqual`, not `===`.

### Domain separation

The two token kinds grant different things — one artifact versus a whole archive — and a token that could be reinterpreted as the other is the kind of mistake that only shows up once somebody tries. They are signed under **different HMAC domains** rather than being one token with a `type` field:

| Token | Domain | Payload |
| --- | --- | --- |
| Document download | `"download-url\|"` | `documentId.artifactId.ownerKey.expiresAt` |
| Batch archive | `"batch-download-url\|"` | `batchId.ownerKey.expiresAt` |

Because the domain string is fed into the HMAC **before** the payload, a signature made under one domain will not verify under the other. The signature check fails before the payload is ever interpreted.

---

## 5. The verification gate

Every export is re-opened and read the way an adversary would, and any accepted value still present **fails the export**: the file is not saved, no download link is issued, and the client is told the export was refused.

The operator's log records how many values leaked; the client is told nothing that would help locate them.

Values shorter than four characters are not asserted on — they collide by coincidence, and a check that fails at random is a check people learn to ignore.

Per-format detail, including what each pipeline is verified by: [[Supported Formats]].

---

## 6. The report cannot leak either

The export report says what the export did: counts by category and style, what the reviewer declined, the two checksums that tie the statement to a specific source and output. It carries **counts and never content** — a report that lists what was removed verbatim is a leak with a covering letter.

`assertReportOmitsValues` (`lib/redaction/report.ts`) makes that a *check* rather than a promise: it runs before the report is stored and throws `ReportLeakError` if any free string in the report contains an accepted value.

Four constants draw the line between strings that are authored by the server, strings from a closed vocabulary that cannot collide, and strings that must be verified:

| Constant | Role |
| --- | --- |
| `AUTHORED_PATHS` | Dotted paths whose contents the server chose — ids, hashes, a timestamp, a MIME type. Skipped, because the check is a substring one and prose collides: a four-letter accepted value like `port` occurs inside `report`. |
| `AUTHORED_PATTERNS` | The attachment list is an array with no fixed paths; its identifier/hash/authored-sentence fields are matched by index pattern. |
| `CLOSED_VOCABULARY` | Enumerated strings that cannot be a redacted value. |
| `MIN_VERIFIABLE_LENGTH = 4` | The same coincidence floor as export verification. |

`pnpm smoke` additionally reads the **delivered bytes** and fails if a redacted value appears in them.

---

## 7. Preset enforcement

`categoryAllowed` applies to **model proposals**, not just to the deterministic detectors — a narrowed preset the contextual pass ignored would be a preset in name only.

And `PRESET_DISCLAIMER` exists because a preset named for a regulation is the failure mode that matters most here. A preset whose id, label or description contains a regulation's name or a compliance claim **fails validation at import**. See [[Redaction Presets]].

---

## 8. Logging

Logs carry ids, stages, durations and error categories. **Never document content, never prompts, never keys.**

This is also why user-facing failure messages come from a fixed table rather than from the thrown error: a parser or driver error is not guaranteed to be free of document content. See [[Processing Workflow]].

---

## 9. Retention and deletion

Documents expire (1h / 6h / 24h / 3 days). A scheduled sweep deletes the source, the normalized model, every export and the row.

**Order matters.** The row is the only thing that knows where the bytes are, so it is deleted **last, and only if storage cleared.** A blob already gone counts as deleted, which is what makes the job idempotent.

Retention can be extended, but the new expiry is computed from **creation** and capped at 72 hours, so renewing repeatedly converges on the ceiling rather than moving it.

> If you self-host, **you must run the sweep yourself.** Nothing outside Vercel reads `vercel.json`. See [[Deployment]].

---

## 10. Reporting a vulnerability

**Use GitHub's private vulnerability reporting:** the [Security tab](https://github.com/Anonify-v2-0/Anonify2.0/security) → *Report a vulnerability*.

Please do **not** open a public issue or PR that demonstrates a bypass, even a small one. The demonstration is the dangerous part: this repo is cloned and run by people on their own documents, and a public recipe reaches them before a fix does.

**Include:** what you did at the level of "upload this file, accept this suggestion, export"; what you got back and which value survived; a **synthetic** file that reproduces it (never a document with somebody's real personal data — `tests/fixtures.ts` builds files of exactly this kind); and the commit or release you tested.

### In scope

- A value survives an export — by copy-paste, `strings`, unzipping the OOXML, an XMP or EXIF block, an undo history, a thumbnail the format kept, or any other route.
- The verification pass can be fooled — an export ships because the check looked for the value in a different normalization than the file stored it in.
- The canvas and the export disagree. A placement bug is a security bug here, not a visual one.
- A redaction that covers rather than removes.
- Cross-tenant reads — a guessable id, a missing ownership check, a signed URL that outlives its grant or works for a different document.
- Content in a log — document text, spans, OCR output, prompts, model responses or keys.
- Key and crypto handling — anything derived rather than random, a nonce reused, a ciphertext accepted without its tag checked.
- A quota or rate limit enforced only in the browser.

### Out of scope (known and written down)

- **Blur and pixelate are not equivalent to a solid fill.** Both re-encode the pixels, but a blurred region of known text is a puzzle with a small answer space. Solid fill is the default, text is **always** filled solid regardless of the chosen style, and the trade-off is stated in the export dialog. An attack on a *blurred face* is expected; recovering pixels a *solid* fill covered is a real bug.
- **A rasterized PDF page loses its text layer.** Known and deliberate — [#40](https://github.com/Anonify-v2-0/Anonify2.0/issues/40).
- **The model missed something.** Detection is a proposal and a human decides. A model *inventing* a value that then got applied **would** be a finding — but the pipeline discards any reported value it cannot locate in the source, so a path around that is worth reporting.
- **The hosted demo has no accounts.** Guessing *your own* cookie is not a finding. Reading somebody else's documents is.
- **Scanner findings with no working proof.** A version bump PR for a real advisory is welcome.

---

## See also

- [[Testing and Benchmarks]] — the twenty-one recovery attempts, and the adversarial suite
- [[Architecture]] — where the boundaries are drawn
- [[Contributing]] — the invariants as a review checklist
