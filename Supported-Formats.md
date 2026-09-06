# Supported Formats

Eleven formats today. The register that defines them lives in **one place** (`lib/documents/formats.ts`), and every list in the app and in the docs mirrors it — so adding a format cannot leave a refusal message naming the old set.

Each format's pipeline is argued through in [`docs/pipelines.md`](https://github.com/Anonify-v2-0/Anonify2.0/blob/main/docs/pipelines.md).

---

## At a glance

| Format | What gets removed | How it is removed |
| --- | --- | --- |
| **PDF** | Text on any page | Redacted pages rasterized with boxes burned in; untouched pages keep selectable text. Scanned pages OCR'd so they are reviewable. |
| **Word (.docx)** | Text nodes, in place | Byte-identical in-place edit — styles, numbering and relationships survive. Headers, footers, footnotes and comments swept, not just the body. |
| **Excel (.xlsx)** | Cells | Cells rewritten; any formula still referencing a redacted address is dropped, because a cached result is a second copy. Hidden sheets read. |
| **PowerPoint (.pptx)** | Slides, speaker notes, layouts, master | The same OOXML surgery across all four. Three of those four are never on screen. |
| **Email (.eml)** | Headers, every body, HTML, quoted replies, attachment filenames, nested messages | Byte-range replacement in the original, so untouched parts come out identical. Attachments in supported formats become child documents of their own. |
| **CSV** | Cells | Parsed into a grid and rewritten cell by cell. |
| **TSV** | Cells | Same grid model as CSV. |
| **Plain text (.txt)** | Offsets | Addressed by offset into the source. |
| **Rich text (.rtf)** | Parsed text | RTF is parsed rather than searched. |
| **Mailbox (.mbox)** | *Nothing — it is a container* | Split into one document per message, each reviewed and exported on its own. The mailbox is never redacted as a file; the batch archive is the output. |
| **Images (PNG, JPEG, WebP)** | Pixels | Pixels replaced and the file re-encoded. EXIF and GPS go too. |

Every export is then re-opened and read the way an adversary would. **A surviving value fails the export rather than shipping** (`lib/redaction/validation.ts`).

---

## PDF — the format that cannot be faked

There is no way to paint over text in a PDF and have it be gone. Overlay rectangles, white text and annotation objects are all recoverable, and people have leaked real information believing otherwise.

- A page carrying an **accepted** redaction is rendered to pixels with the boxes burned in and rebuilt from that raster.
- Pages **without** redactions are copied through and keep their selectable text.
- **Scanned pages** are read with OCR so they are reviewable like any other page.
- **Images inside a PDF** are analyzed, not skipped.

**Verified by:** extracted text; a raw byte scan with whitespace, parens and escapes stripped (so glyph-spaced text cannot slip through); the absence of `/Annots` and `/Redact` objects; and re-extraction confirming the redacted page now has zero spans.

**Known cost:** a rasterized page loses its text layer, so it is no longer selectable or screen-reader accessible. That is the honest trade for actual removal. Preserving the text layer via content-stream surgery is [#40](https://github.com/Anonify-v2-0/Anonify2.0/issues/40) — the open item with the most leverage per line of code.

---

## DOCX — surgery, not reconstruction

The text nodes that carry the characters are edited **in place**, so styles, numbering and relationships survive byte-identical. Rebuilding the document would be easier and would destroy everything about it that made it a Word document.

Headers, footers, footnotes and comments are **extracted and reviewable**, not merely swept on the way out — you cannot decide about a value you were never shown.

**Verified by:** concatenating every `.xml` and `.rels` part and searching it; confirming the package still opens and still has its heading, its table, and its bold run.

---

## XLSX — the format with the most hiding places

Cells are rewritten, and any formula still referencing a redacted address is **dropped**, because a cached result is a second copy of the value.

Hidden sheets and hidden rows are read and rendered like visible ones — a hidden worksheet is exactly where a value goes to survive a redaction pass.

**Verified by:** re-reading every cell of every sheet including hidden ones; scanning every XML part; asserting `<f>B2</f>` is gone; checking the shared string table directly.

---

## PPTX — four places, one of them on the screen

The same OOXML surgery, across the **slides**, the **speaker notes**, the **layouts** and the **master**. Three of those four are never on screen, and a deck that redacts only its slides ships the other three.

**Verified by:** the whole package rather than the visible slide text, and reopening the export as an OOXML package to confirm every part is still there.

---

## EML — a tree, not a text file with a header

A message is a tree. Every header, every text part, the visible text of every HTML part, quoted replies, attachment filenames and nested messages are all reviewable, and the export replaces **byte ranges in the original**, so untouched parts come out identical.

**Attachments are documents.** An attachment in a supported format becomes a child document of its own, is reviewed and redacted like any other, and is substituted back into the message. A message with attachments therefore arrives as a **batch**.

Resource limits are its own: MIME depth, part count, decoded text, header size, attachment count and nesting are bounded independently of the upload ceiling. Raising the size a file may be must never be the same decision as allowing unlimited complexity.

**Verified by: two parsers.** Ours can enumerate the tree at every depth — but a redaction system checking its own work with its own parser is grading its own homework, and the failure that matters is an output only this code can read. `postal-mime` is the independent reader: if it cannot parse the export, the export failed.

---

## MBOX — a mailbox is a batch

A mailbox is not a document, it is hundreds of them. It **expands** into a batch: one document per message, each indistinguishable from the same `.eml` uploaded off a desktop.

That expansion is the point. The decisions a reviewer makes carry across every message — "this recurring name is a colleague, not a subject" answered once and applied to nine hundred messages is work nobody would do by hand.

- Splitting is **bounded and fails closed**.
- A `From ` line inside a message body does not fracture the message.
- The mailbox is never redacted as a file. The **batch archive** is the output.
- It is charged no quota of its own; each message costs what the same `.eml` would have. Expansion bounds are in [[Configuration]].

**Verified by: conservation, not absence.** Every other pipeline asks "is the value gone from the artifact?". A mailbox has no artifact, and its failure mode is arithmetic: a splitter that quietly drops the messages it does not recognise produces a batch that looks entirely normal and is missing exactly the unusual ones — which are the ones worth reviewing.

---

## CSV / TSV — a grid, parsed rather than split

Parsed into a grid and rewritten **cell by cell**, so a value next to a comma inside a quoted field cannot shift every row after it.

**Verified by:** re-parsing the export as a grid and reading every cell. A value hiding in a field the parser cannot reach would not be found by searching the file as one blob — and an export that no longer parses is a failure in its own right.

---

## TXT — offsets, and nothing invented

Addressed by offset into the source.

**Verified by:** the exact resulting text.

---

## RTF — visible text is not contiguous

RTF is **parsed** rather than searched, because a word processor splits a value across formatting groups and the string is often not in the file at all.

**Verified by:** reparsing the exported document, which also proves it still opens — a file that does not throws there rather than passing for want of a match.

---

## Images — pixels, or it did not happen

Pixels are replaced and the file re-encoded. **EXIF and GPS go too.**

Three removal styles exist. They are not the same guarantee, and the export report records which was used:

| Style | Guarantee |
| --- | --- |
| **Solid fill** | The source pixels are gone. The default, for that reason. |
| **Blur** | Source pixels destroyed in the export, but heavily blurred content can in principle be attacked. |
| **Pixelate** | Same caveat as blur. |

**Verified by:** sampling the redacted region's mean colour; confirming untouched areas are unchanged; confirming the output differs from the source; confirming EXIF is absent and the copyright string is not in the bytes.

---

## Formats that are not supported yet

| Format | Status |
| --- | --- |
| **PST** (Outlook archives) | Planned — [#90](https://github.com/Anonify-v2-0/Anonify2.0/issues/90). MBOX proved the container→batch path; PST is the same *shape* behind an opaque binary container with no native Node parser. |
| **HTML email, rendered as HTML** | Open — [#101](https://github.com/Anonify-v2-0/Anonify2.0/issues/101). HTML bodies are currently flattened to plain text at both processing and rendering. |

`tests/adversarial.test.ts` includes cases for formats not yet handled, so an unsupported file is refused rather than half-read.

---

## See also

- [[Redaction Engine]] — how the values are found in the first place
- [[Security Model]] — the verification gate every export passes through
- [[Roadmap]] — format work in flight
