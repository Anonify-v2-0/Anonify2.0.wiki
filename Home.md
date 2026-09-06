# Anonify

**AI-assisted document redaction.** Upload a PDF, Word document, spreadsheet, deck, email, mailbox, CSV, text file or image; the system proposes what looks sensitive; you decide; the export removes it.

> The governing rule: **AI proposes, the application applies, and only what a person accepted is removed.**
>
> A beautiful editor that leaves the original text under a black rectangle is not a redaction system.

![Anonify: a document is uploaded, suggestions appear, the reviewer accepts and rejects them, and a redacted file is exported](https://raw.githubusercontent.com/Anonify-v2-0/Anonify2.0/main/public/anonify-workflow-readme.gif)

---

## Start here

| I want to… | Go to |
| --- | --- |
| Run it on my own machine | **[[Getting Started]]** |
| Know what it can redact | **[[Supported Formats]]** |
| Understand how it is built | **[[Architecture]]** · **[[Processing Workflow]]** |
| Understand how detection works | **[[Redaction Engine]]** · **[[Redaction Presets]]** |
| Configure limits, quotas, drivers | **[[Configuration]]** |
| Call it from code | **[[API Reference]]** · **[[Data Model]]** |
| Deploy it | **[[Deployment]]** |
| Trust it | **[[Security Model]]** · **[[Testing and Benchmarks]]** |
| Fix something that broke | **[[Troubleshooting]]** |
| Contribute | **[[Contributing]]** · **[[Good First Issues]]** · **[[Roadmap]]** |

---

## What it does, in one pass

```mermaid
flowchart LR
    U["Upload<br/>browser → blob storage"]
    I["Ingest<br/>sniff · checksum · seal"]
    E["Extract<br/>pages, spans, geometry"]
    D["Detect<br/>regex first,<br/>model for context only"]
    R["Review<br/>accept · reject · manual · rules"]
    X["Export<br/>remove · verify · checksum"]
    P["Report<br/>counts + both checksums"]
    U --> I --> E --> D --> R --> X --> P
```

Four layers, kept deliberately separate:

| Layer | What it is | Where |
| --- | --- | --- |
| **A. Source** | The uploaded file. Never mutated. | Blob storage, AES-256-GCM sealed |
| **B. Normalized** | Pages, spans with geometry, runs, sheets, regions | `lib/documents/*`, `types/document.ts` |
| **C. Redactions** | The record of what should be removed | `types/redaction.ts`, `lib/redaction/*` |
| **D. Output** | A new document generated from A + accepted C | `lib/redaction/export.ts` |

Detail: **[[Architecture]]**.

---

## The two ideas that matter most

**Human review.** Detection produces *suggestions*; only an accepted suggestion reaches the exporter. That is the difference between a tool that redacts *for* you and a tool you redact *with* — and it is what makes a wrong suggestion a non-event instead of a data loss.

**Verification as a gate.** Every export is re-opened and read the way an adversary would — extracted PDF text, every OOXML part, every sheet including hidden ones, sampled pixels, EXIF — and refused if an accepted value survived. A surviving value **fails the export** rather than shipping.

Detail: **[[Security Model]]**.

---

## Eleven formats

PDF · DOCX · XLSX · PPTX · EML · MBOX · CSV · TSV · TXT · RTF · Images (PNG/JPEG/WebP)

Each format's redaction model, and how each is verified: **[[Supported Formats]]**.

---

## Quick install

```bash
git clone https://github.com/Anonify-v2-0/Anonify2.0.git && cd Anonify2.0
pnpm install
pnpm setup --local      # generates the secrets, writes .env
docker compose up -d    # Postgres, MinIO, migrations, then Anonify
                        # http://localhost:3000
```

No accounts, no external services, nothing leaves the machine. Full walkthrough: **[[Getting Started]]**.

---

## Project status

Current release: **v1.1.0**. License: **Apache-2.0**.

Work in flight and where help is wanted: **[[Roadmap]]**.

The standing ask: **benchmark it**. The architecture claims that deterministic detection plus a narrow model pass costs far fewer tokens than sending documents to a model, at comparable quality. Nobody has measured that, and it could be wrong. See **[[Testing and Benchmarks]]**.
