# Research Library — How This Works

**Book topic:** [Insert topic]

---

## Purpose

This folder is the central repository for all usable research content captured during Phase 2. The goal is a system where the ghostwriter can quickly find every story, framework, quote, or reframe relevant to a given chapter — without hunting across a dozen documents.

The Research Tagging Sheet is the master index for tracking and rating. This library is where the actual content lives.

---

## Two-Layer Architecture

The library uses a **two-layer system** to stay navigable at scale:

**Layer 1 — Category index files** (the 8 files below)
Each file is a scannable index. Every entry has a short summary (~150 words max), metadata, and a status. For short content types — quotes, portable stories, short external examples — the full content lives right here. For longer content, the index entry links to a separate file.

**Layer 2 — Individual documents** (in subfolders)
Anything with a full transcript, a detailed story write-up, or a complex framework description gets its own file. The index entry in the category file stays short and points to it.

**The rule:**
- Entry fits in ~300 words or less → keep it inline in the category file
- Entry exceeds ~300 words, or includes a transcript → give it its own file, link from the index

---

## The 8 Index Files

| File | Content | Format |
|---|---|---|
| `Personal Stories.md` | Dan's own experiences | Index — short entries inline; long stories link to `Personal Story Docs/` |
| `Client Stories.md` | Coaching client stories | Index only — all full content lives in `Interviews/` or `Client Story Docs/` |
| `External Stories.md` | Published examples, research, public figures | Mostly inline (summaries) — long entries link to `External Story Docs/` |
| `Dan's Frameworks.md` | Models and systems Dan teaches | Index — concise frameworks inline; complex ones link to `Framework Docs/` |
| `External Frameworks.md` | Frameworks from other thinkers | Mostly inline (summaries) |
| `Dan's Quotes.md` | Dan's one-liners and signature phrases | Always inline — quotes are short by nature |
| `External Quotes.md` | Quotes from others for use in the book | Always inline |
| `Portable Stories.md` | Contrarian takes and reframes | Always inline — portable stories must be short to work |

---

## Subfolders for Long-Form Content

```
Research Library/
├── Personal Story Docs/       ← Individual files for longer Dan personal stories
├── Client Story Docs/         ← Individual files for client stories not in Interviews/
├── External Story Docs/       ← Individual files for long external examples
└── Framework Docs/            ← Individual files for complex multi-part frameworks
```

**Note on Client Stories:** Interview Docs already live in `Phase 2 - Research/Interviews/`. The `Client Stories.md` index should link directly to those files — don't duplicate the content. `Client Story Docs/` is for stories that came from coaching call transcripts without a corresponding interview doc.

---

## Index Entry Format

Every entry in a category file follows this structure — kept deliberately short:

```
---

## [ID] — [One-line title]

**Source:** [Where this came from]
**Date captured:** [Date]
**Tags:** [Topic keywords]
**Strength:** [1–5]
**Status:** [ ] Raw [ ] Refined [ ] In blueprint [ ] Used in draft
**Full doc:** [Link / filename — or "inline" if the content is here]

**Summary:**
[2–4 sentences max. What is this? Why does it matter for the book?]

**Notes:**
[Anything the ghostwriter needs to know before using this.]

---
```

When content is inline (short enough to live in the category file), add a **Content:** field after the summary with the full text.

---

## Individual Document Format

For any entry that gets its own file, use this structure. Save the file as `[ID] — [Short title].md` in the relevant subfolder.

```
# [ID] — [Full Title]

**Category:** [Personal Story / Client Story / External Story / Framework / etc.]
**Source:** [Full source details]
**Date captured:** [Date]
**Tags:** [Topic keywords]
**Strength:** [1–5]
**Status:** [ ] Raw [ ] Refined [ ] In blueprint [ ] Used in draft

---

## Summary
[2–4 sentences — same as the index entry]

---

## Full Content
[The complete content — story written out fully, framework described in detail,
transcript pasted in, etc. No length limit here.]

---

## Notes
[Context, caveats, follow-up actions needed]
```

---

## ID Conventions

| Prefix | File | Example |
|---|---|---|
| PS | Personal Stories | PS-001 |
| CS | Client Stories | CS-001 |
| ES | External Stories | ES-001 |
| DF | Dan's Frameworks | DF-001 |
| EF | External Frameworks | EF-001 |
| DQ | Dan's Quotes | DQ-001 |
| EQ | External Quotes | EQ-001 |
| PO | Portable Stories | PO-001 |

---

## Who Adds Content and When

| Source | Who captures it | When | Goes in |
|---|---|---|---|
| Dan's personal stories | Ghostwriter | Step 4 | `Personal Stories.md` (+ doc if long) |
| Client stories from transcripts | Ghostwriter | Step 5 | `Client Stories.md` → `Client Story Docs/` |
| Client stories from interviews | Book CEO / Ghostwriter | Step 6 | `Client Stories.md` → links to `Interviews/` |
| External stories and research | Ghostwriter | Steps 4 + 8 | `External Stories.md` (+ doc if long) |
| Dan's frameworks | Ghostwriter | Step 4 | `Dan's Frameworks.md` (+ doc if complex) |
| External frameworks | Ghostwriter | Steps 4 + 8 | `External Frameworks.md` |
| Dan's quotes | Ghostwriter | Step 4 | `Dan's Quotes.md` (always inline) |
| External quotes | Ghostwriter | Steps 4 + 8 | `External Quotes.md` (always inline) |
| Portable stories | Book CEO + Ghostwriter | Steps 7 + Phase 3 | `Portable Stories.md` (always inline) |

---

## Strength Rating Guide

| Rating | Meaning |
|---|---|
| **5** | Exceptional. Could anchor a chapter. Highly original, emotionally compelling, or perfectly illustrative. |
| **4** | Strong. Clearly belongs in the book. |
| **3** | Good. Usable but may need more context or a follow-up interview. |
| **2** | Weak. The kernel is there but execution or specificity isn't strong enough yet. |
| **1** | Marginal. Captured for completeness but unlikely to make the final cut. |

---

## How the Ghostwriter Uses This Library

**When building a Chapter Blueprint:**
1. Open the category index files relevant to the chapter
2. Search (Ctrl+F) for the chapter's topic keywords
3. Review matching entries — open linked docs as needed
4. Pull the strongest candidates into the blueprint's story and framework sections
5. Mark used entries **Status: In blueprint**

**When writing the draft:**
Any entry written into a chapter moves to **Status: Used in draft**.

**When looking for what's available:**
The Book CEO can scan the index files at any time to see what's been captured (Raw), what's been placed (In blueprint), and what's been written (Used in draft). This makes gap analysis in Step 8 straightforward.

**When pasting into an AI tool:**
For AI-assisted work, paste the relevant index file (not the full docs). The summaries give the AI enough to identify relevant material and recommend which entries to open in full.

---

## Why Not Notion / Airtable / Google Sheets

- **Notion/Airtable:** Adds software dependency, login requirements, and sync issues. Content gets trapped in a tool.
- **Google Sheets:** Works for the index layer but can't store structured long-form text cleanly. Already in use for survey response collection — keep it there.
- **Markdown:** AI-native, no dependency, searchable, consistent with every other document in this project. The two-layer system solves the "one giant file" problem without adding complexity.
