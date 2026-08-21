# Notion Database Schema — Research Library

**Book topic:** [Insert topic]
**Last updated:** [Date]

This document defines the Notion database architecture for the Research Library. One unified database holds all 8 content types. Content type is a property, not a separate database — this keeps search, filtering, and AI querying simple.

---

## Architecture Overview

```
Notion Workspace
├── Research Library (Database)          ← All 8 content types, one database
├── Chapters (Database)                  ← Linked via relation
└── Interview Docs (Linked pages)        ← Referenced by URL in Client Story records
```

**Why one database, not eight:**
- Single search across all content types
- One Claude query to pull everything relevant to a chapter
- Status tracking, gap analysis, and cross-type filtering all work without joins
- Type-specific properties are hidden in views where irrelevant — Notion handles this cleanly

---

## Database: Research Library

### Title Property
| Property | Type | Notes |
|---|---|---|
| **Name** | Title | One-line entry title. Format: `[ID] — [Descriptive title]` e.g. `PS-001 — How Dan Fired His COO` |

---

### Core Properties (All Content Types)

| Property | Type | Options / Notes |
|---|---|---|
| **ID** | Text | PS-001, CS-001, ES-001, DF-001, EF-001, DQ-001, EQ-001, PO-001. Manually assigned. Sequential within type. |
| **Content Type** | Select | Personal Story / Client Story / External Story / Dan's Framework / External Framework / Dan's Quote / External Quote / Portable Story |
| **Status** | Select | Raw / Refined / Assigned to Chapter / In Blueprint / Used in Draft |
| **Strength** | Select | 1 / 2 / 3 / 4 / 5 — use Select (not Number) so you can color-code: 5 = green, 1 = red |
| **Tags** | Multi-select | Topic keywords. Keep a controlled vocabulary — agree on tag list early and stick to it (e.g. Hiring, Delegation, Systems, Mindset, Revenue, Team, Culture, Accountability) |
| **Source** | Text | Where this came from. YouTube link, coaching call date + timestamp, book title + page, podcast name + episode. Be specific. |
| **Date Captured** | Date | When added to the database |
| **Potential Chapter** | Relation | → Chapters database. Multi-entry (a story can belong to more than one chapter candidate) |
| **Summary** | Text | 2–4 sentences. What is this? Why does it belong in the book? |
| **Notes** | Text | Anything the ghostwriter or Book CEO needs to know before using this. Flag conflicts, follow-up needs, version discrepancies. |

---

### Type-Specific Properties

These properties only apply to certain content types. In type-filtered views, hide the irrelevant ones.

#### Client Stories Only

| Property | Type | Options / Notes |
|---|---|---|
| **Client Alias** | Text | The name or alias used in this record |
| **Real Name** | Text | Actual name — keep this visible only to Book CEO. Use a Notion permission layer if needed. |
| **Consent to be Named** | Select | Yes / No / Not yet asked |
| **Story Completeness** | Select | Complete / Partial (outcome missing) / Fragment |
| **Source Type** | Select | Coaching call transcript / Survey + interview / Both |
| **Interview Doc URL** | URL | Link to the Interview Doc in `Interviews/` folder (or the Notion page equivalent) |

#### Personal Stories & Client Stories & External Stories

| Property | Type | Options / Notes |
|---|---|---|
| **Story Completeness** | Select | Complete / Partial / Fragment — applies to all story types |

#### Dan's Frameworks Only

| Property | Type | Options / Notes |
|---|---|---|
| **Named by Dan** | Checkbox | Is this framework explicitly named by Dan, or does it need a name? |
| **Framework Name** | Text | Official name if named. Leave blank if naming needed. |
| **Visual Potential** | Checkbox | Does this framework lend itself to a diagram or visual? |
| **Visual Description** | Text | Brief description of the visual form if Visual Potential = checked |

#### External Frameworks & External Stories & External Quotes Only

| Property | Type | Options / Notes |
|---|---|---|
| **Author / Source Person** | Text | Name of the author, researcher, or figure |
| **Publication / Source Title** | Text | Book title, journal name, article name |
| **Year** | Number | Year published or year of the event |

#### Dan's Quotes & External Quotes

| Property | Type | Options / Notes |
|---|---|---|
| **Quote Text** | Text | The full quote — short quotes can live here in the property rather than in the page body |

---

### Computed / Rollup Properties (Optional — add once database is populated)

| Property | Type | Notes |
|---|---|---|
| **Chapter Count** | Rollup | How many chapters this entry is assigned to — helps spot over-relied-on material |
| **Days Since Captured** | Formula | `now() - Date Captured` — useful for surfacing stale Raw entries during gap analysis |

---

## Database: Chapters

A second database, linked to Research Library via relation, so the ghostwriter can open a chapter record and see every assigned story, framework, and quote in one view.

| Property | Type | Notes |
|---|---|---|
| **Chapter Name** | Title | e.g. `Chapter 4 — The Hiring Trap` |
| **Chapter Number** | Number | |
| **Theme / Core Idea** | Text | One-sentence summary of the chapter's argument |
| **Primary Framework** | Relation | → Research Library, filtered to Dan's Frameworks |
| **Stories Assigned** | Relation | → Research Library, filtered to story types |
| **Quotes Assigned** | Relation | → Research Library, filtered to quote types |
| **Blueprint Status** | Select | Not started / In progress / Complete / Dan approved |
| **Draft Status** | Select | Not started / In progress / V1 complete / Off-site revised / Final |
| **Word Count** | Number | Track actual draft word count |
| **Notes** | Text | Chapter-level notes, open questions, Dan feedback |

---

## Page Body Structure

Every record's Notion page body follows a consistent structure. Properties handle metadata — the page body holds the actual content.

### Stories (Personal, Client, External)

```
## Summary
[2–4 sentences — same as the Summary property. Repeat here so the page is self-contained.]

---

## Full Story
[The complete story written out. No length limit. For client stories from coaching calls,
paste the relevant transcript excerpt here, then write a narrative version below it.]

---

## Transcript Excerpt (if applicable)
[Paste the raw transcript section here — timestamp, speaker labels, full text.
This is what makes the narrative version accurate.]

---

## Recommended Use
[How should the ghostwriter use this? Opening hook? Mid-chapter illustration?
Chapter closing? Supporting evidence? Note the ideal placement and why.]

---

## Notes
[Anything not captured in properties. Version conflicts, follow-up needed, consent status,
how Dan tells this story differently across different sources.]
```

### Dan's Frameworks

```
## Summary
[2–4 sentences — same as Summary property.]

---

## The Framework
[Describe the framework in full. For simple frameworks: the steps, the logic, the structure.
For complex frameworks: use headers for each component. Include the visual description
if Visual Potential = Yes.]

---

## Dan's Own Words
[A direct quote of Dan explaining the framework — even rough/informal.
Essential reference for the ghostwriter. Ideally verbatim from a coaching call or video.]

---

## How This Shows Up in Coaching
[Examples of Dan applying this framework with clients. What problem triggers it?
What result does it produce? This is the proof the framework works in the real world.]

---

## Notes
[Naming conflicts, overlap with other frameworks, unresolved questions,
Simon Bowen pressure-test notes.]
```

### External Frameworks & External Stories

```
## Summary
[2–4 sentences — same as Summary property.]

---

## Full Content
[The detailed description, research findings, story, or framework explanation.
For published research, include the key data and conclusions. For stories, write it out fully.]

---

## Source Material
[Key quotes from the source. If a book, relevant page references.
If a study, the key statistic or finding verbatim.]

---

## How It Connects to Dan's Argument
[Why does this external content belong in the book? What does it validate, contrast with,
or build on from Dan's frameworks? Make the link explicit.]

---

## Notes
[Anything the ghostwriter needs to verify, update, or confirm before using.]
```

### Quotes (Dan's & External)

```
## The Quote
[Full verbatim quote — even if it's also in the Quote Text property.]

---

## Context
[When/where did Dan say this, or where did this quote come from?
What was the surrounding conversation? What point was being made?]

---

## Suggested Use
[Where in the book does this quote work best? Opening of a chapter? Epigraph?
Mid-argument punctuation? Pull quote for a section break?]
```

### Portable Stories

```
## The Reframe
[The contrarian take or unique perspective, stated as a single punchy assertion.
This should be quotable and shareable on its own.]

---

## The Logic
[Why is this reframe true? Walk through the argument step by step.
This is what the ghostwriter uses to build the supporting paragraph.]

---

## The Counter-Intuition
[What does the conventional wisdom say? Why is the conventional wisdom wrong?
The contrast is what makes portable stories work.]

---

## Examples
[Real examples that prove the reframe. Can be Dan's clients, public figures,
market data, or historical examples.]

---

## Suggested Placement
[Chapter number/theme where this lands best. Note if it works in multiple places.]
```

---

## Views to Build

### Table Views

| View Name | Filter | Group By | Sort | Visible Properties |
|---|---|---|---|---|
| **All Records** | None | None | Date Captured desc | Name, ID, Content Type, Status, Strength, Tags, Potential Chapter |
| **Stories** | Content Type is Personal Story OR Client Story OR External Story | None | Strength desc | Name, ID, Content Type, Status, Strength, Story Completeness, Potential Chapter |
| **Frameworks** | Content Type is Dan's Framework OR External Framework | None | Strength desc | Name, ID, Content Type, Status, Strength, Named by Dan, Visual Potential, Potential Chapter |
| **Quotes** | Content Type is Dan's Quote OR External Quote | None | Date Captured desc | Name, ID, Content Type, Status, Strength, Tags |
| **Portable Stories** | Content Type is Portable Story | None | Strength desc | Name, ID, Status, Strength, Tags, Potential Chapter |
| **By Chapter** | None | Potential Chapter | Strength desc | Name, ID, Content Type, Status, Strength |
| **Client Stories** | Content Type is Client Story | None | Story Completeness | Name, ID, Status, Strength, Client Alias, Consent to be Named, Story Completeness, Source Type |

### Board Views

| View Name | Group By | Filter | Notes |
|---|---|---|---|
| **Status Board** | Status | None | Drag cards across Raw → Refined → Assigned → In Blueprint → Used in Draft |
| **Strength Board** | Strength | None | Quickly see distribution of 5s, 4s, 3s — useful for gap analysis |

### Gallery View

| View Name | Filter | Card Preview | Notes |
|---|---|---|---|
| **Story Gallery** | Strength is 4 OR 5 | Summary | Visual scan of best story candidates |
| **Framework Gallery** | Content Type is Dan's Framework | Summary | Quick review of all Dan frameworks |

### Filtered Views for Common Queries

| View Name | Filter | Purpose |
|---|---|---|
| **Top Candidates** | Strength is 5 | The shortlist — what's ready to use |
| **Needs Follow-Up** | Status is Raw AND Story Completeness is Partial | What the ghostwriter still needs to complete |
| **Unplaced Material** | Status is Raw OR Refined, Potential Chapter is empty | Gap analysis — what's captured but not assigned |
| **Chapter 1 Material** | Potential Chapter contains Chapter 1 | Pull everything relevant to a given chapter |
| **No Consent** | Content Type is Client Story AND Consent to be Named is Not yet asked | Consent outreach tracking |

---

## How Claude Queries This Database (MCP Integration)

With the Notion MCP server connected to Claude Code, Claude can:

**Direct queries:**
- "Show me all Strength 4–5 stories tagged with 'delegation' that aren't yet in a blueprint"
- "What frameworks does Dan have that relate to hiring? Show me summary and status for each."
- "Find all client stories where Story Completeness is Partial — what follow-ups are still needed?"

**Chapter prep:**
- "Pull everything assigned to Chapter 3. Give me frameworks first, then personal stories, then client stories, then quotes. Note the strength of each."

**Gap analysis:**
- "How many entries do we have per content type? Which content types are thin?"
- "What tags have the most content? What tags have fewer than 3 entries?"

**Draft support:**
- "I'm writing the opening of Chapter 5. The theme is [X]. Find the strongest story candidate and the most relevant Dan framework. Show me the summary and Dan's own words."

**Setup:** Connect the Notion MCP server, point Claude at the Research Library database ID, and give it read access. Write access is optional — you may prefer Claude to suggest additions and have a human log them.

---

## Tag Vocabulary (Starter List)

Agree on tags before populating. Add new tags sparingly — too many tags makes filtering useless.

Suggested starter set (adjust to the book's topic):
`Hiring` / `Delegation` / `Systems` / `Mindset` / `Revenue` / `Team` / `Culture` / `Accountability` / `Leadership` / `Growth` / `Founder` / `Operations` / `Sales` / `Marketing` / `Product` / `Burnout` / `Freedom` / `Constraints` / `Decision-making` / `Communication`

---

## Setup Checklist

- [ ] Create Notion workspace (or use existing)
- [ ] Create **Research Library** database with all properties above
- [ ] Create **Chapters** database with all properties above
- [ ] Link the two databases via relations
- [ ] Build all 7 table views
- [ ] Build 2 board views
- [ ] Build 2 gallery views
- [ ] Build 5 filtered views
- [ ] Set property visibility per view (hide type-specific properties where irrelevant)
- [ ] Agree on tag vocabulary and add all tags to the Tags multi-select
- [ ] Add Strength color-coding (5 = green, 4 = blue, 3 = yellow, 2 = orange, 1 = red)
- [ ] Connect Notion MCP server to Claude (get database ID from Notion URL)
- [ ] Migrate existing markdown entries from Research Library `.md` files
- [ ] Brief ghostwriter on how to add entries and what each field means

---

## Migration from Markdown Files

The 8 markdown category files (`Personal Stories.md`, `Dan's Frameworks.md`, etc.) remain useful as the **offline backup and format reference**. Notion is the live working database.

Migration steps:
1. For each entry in a markdown file, create a new record in Notion
2. Copy all metadata into properties
3. Paste full content into the page body using the relevant template above
4. Set Status = Raw (review and upgrade as warranted)
5. Archive the markdown files once migration is complete — do not delete, keep as reference

**Do not migrate survey/interview data from Google Sheets into Notion.** The Sheets are the source of truth for survey responses. The Notion Client Story record links back to the Sheet row and the Interview Doc.
