# Chunk Strategy: BACS Knowledge Base

## What this document is

This document explains how the *Becoming a Creative Strategist* guide should be broken up for RAG ingestion — and why. It is written for both the engineer doing the implementation and non-technical stakeholders who need to understand the decisions.

The machine-readable chunk map is in `chunk-map.json`. This document is its rationale.

---

## The core problem with chunking a narrative

Most RAG ingestion pipelines chunk by character count or paragraph break. That works fine for reference material — FAQs, documentation, glossaries. It breaks down for narrative content.

The BACS guide is a narrative. Its arguments build. Its insights earn their conclusions. A chunk that cuts mid-argument retrieves the setup without the payoff. A chunk that splits a quote from its context retrieves a sentence that sounds generic instead of pointed.

The chunk map in this repo was built around one rule: **a chunk ends where an argument ends, not where a paragraph ends.**

---

## Chunk types

Every chunk in the map is tagged with one of three types:

| Type | What it is | Retrieval behaviour |
|---|---|---|
| `core_content` | The main prose of the guide — narrative, argument, advice | Retrieved in response to open-ended questions about the role, skills, career |
| `callout` | Standalone boxed insights — high-density, self-contained | Retrieved directly for specific provocations or mindset questions |
| `reference` | Tables, checklists, glossaries | Retrieved directly for definition or checklist queries |

`callout` and `reference` chunks are designed for **precision retrieval** — they should surface cleanly when a user asks a specific question ("what metrics should I know?", "is my brief ready?"). They should not be embedded inside larger chunks.

---

## Metadata fields

Each chunk carries the following metadata. Engineers: these should be indexed and used to weight or filter retrieval.

### `career_stage`
Values: `junior` | `mid` | `senior` | `all`

The most important retrieval filter. The mentor's self-assessment flow (see `/conversation-flows`) establishes where the user is in their career at session start. Weight retrieval toward chunks matching the user's `career_stage`. A senior practitioner asking about AI workflows should land in `3.3-systems`, not `3.1-fundamentals`.

### `difficulty`
Values: `foundational` | `intermediate` | `advanced`

Secondary filter. Use in combination with `career_stage` to calibrate depth. A junior user asking a sophisticated question should get foundational framing first, then intermediate depth.

### `topic_tags`
Free-form array. Used for semantic retrieval — the topic tags are not exhaustive, they are the most likely query terms a user would use to reach this chunk. Expand as the agent learns from session patterns.

### `type`
Used to prioritise `reference` and `callout` chunks for direct-answer queries before searching `core_content`.

---

## Pre-ingestion checklist

Before any chunk is ingested, the following must be completed. These are not optional — they protect the agent's persona.

- [ ] **Remove all practitioner names.** The agent speaks from absorbed wisdom, not citation. Every named reference (Dara Denney, Sophia Beauvoir, Bobby Taslimi, etc.) must be removed or replaced with anonymous framing ("one senior strategist", "a practitioner who built the function from scratch"). See the persona spec in `/agent-identity` for the approved anonymous framing register.
- [ ] **Strip design-brief formatting notes from chunk `2.2-week-in-life`.** The section contains production instructions addressed to a designer (calendar layout, colour coding, block widths). These are not content. Remove everything from "DESIGN BRIEF FOR BRITT" through the reference image placeholder.
- [ ] **Remove INSERT GRAPHIC placeholders** in `flywheel-research` and `3.3-systems`. These are production markers, not content.
- [ ] **Strip timestamps** from all section headers. Any string matching the pattern `[timestamp]` or inline time references in headers should be removed.
- [ ] **Exclude the practitioner bios appendix entirely.** Do not ingest `appendix-bios`. The agent does not surface practitioner identities.
- [ ] **Do not ingest any content attributed to Josh LeGuern or Meredith Unger.** These sources are flagged for removal in editorial review. If any quotes remain in the guide draft at time of ingestion, exclude them.
- [ ] **Treat Hannah Houg as unconfirmed.** Do not ingest any content where Hannah Houg is the named source until editorial clearance is confirmed.

---

## Chunks that need special handling

### `2.2-week-in-life`
This section was designed as a visual calendar in the PDF. The raw text in the guide file contains both the narrative content *and* the design brief for the layout. The content worth ingesting is the per-practitioner day structure and the time allocation observations — not the colour-coding instructions or block-width percentages. A human editor should clean this chunk before ingestion; automated stripping is likely to remove content as well as noise.

### `closing-letter`
Do not split this chunk under any circumstances. It is the emotional payoff of the guide — the "don't wait for permission" argument that runs through the Menno origin story to the closing line. Splitting it produces fragments that sound motivational but lose the argument that earns the motivation. Retrieve in full or not at all.

### `intro`
Same principle. The opening Naomi arc is not a summary of what the guide is about — it *is* the argument. A chunk that starts mid-arc loses the identity recognition moment the guide is built around.

### `appendix-research`
This chunk is included for credibility queries ("how do you know this?", "where does this data come from?"). Strip all practitioner and interviewer names before ingestion. The methodology can be described without attribution.

---

## What not to do

**Do not re-chunk by character count.** The chunks in the map were sized by argument, not by token length. Some are short (callouts, reference tables). Some are long (the first-year arc, the career paths section). This is intentional.

**Do not merge flywheel stages.** Research, ideation, briefing, and analysis are four separate retrieval targets. A user asking "how do I write a brief?" should land in `flywheel-briefing`, not a merged 2.1 blob that buries the briefing content under research and ideation.

**Do not strip the resource links.** The guide contains inline links to Motion resources (Creative Research tool, AI tagging, the Creative Strategy Library). These are part of the product — the mentor should be able to surface them. Keep them in the relevant chunks.

---

## Recommended ingestion order

Ingest in this order to make incremental testing easier:

1. `reference` chunks first — these are the easiest to test for precision retrieval
2. `callout` chunks second
3. `core_content` chunks last, starting with `intro` and `closing-letter` to validate persona integrity before ingesting the instructional content
