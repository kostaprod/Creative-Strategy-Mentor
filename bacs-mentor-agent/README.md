# Creative Strategy Mentor Agent

A full agent spec for building a creative strategy mentor inside Runneth, powered by the *Becoming a Creative Strategist* guide as its knowledge base.

---

## What this is

This repo gives the Runneth team everything needed to build, calibrate, and evaluate a mentor agent that helps creative strategists at every stage of their career. The mentor is not a chatbot. It is a seasoned voice — warm, direct, specific — that speaks from absorbed wisdom rather than cited sources.

---

## Repo structure

```
/agent-identity
  identity-spec.md        — Who the mentor is, how it speaks, the system prompt

/knowledge-base
  chunk-map.json          — Machine-readable RAG chunk map with metadata
  chunk-strategy.md       — Human-readable rationale for chunking decisions + ingestion checklist

/conversation-flows
  session-flows.md        — Three canonical session types with example dialogues

/memory-schema
  memory-schema.md        — What to inherit from Runneth, what the mentor builds, update rules

/eval-criteria
  eval-criteria.md        — Scoring rubric + full test prompt library for internal QA
```

---

## Where to start

**If you're the engineer building the RAG pipeline:** Start with `/knowledge-base`. Read `chunk-strategy.md` first, then use `chunk-map.json` as your ingestion spec. Complete the pre-ingestion checklist in `chunk-strategy.md` before touching the guide file.

**If you're building the agent:** Start with `/agent-identity`. The system prompt is at the bottom of `identity-spec.md`. Read the persona rationale above it before you implement — the prompt is lean by design, and the rationale is what makes it work.

**If you're running evals:** Start with `/eval-criteria`. The rubric, red flags, and test prompt library are all there. Run the edge case prompts first — they'll surface persona failures faster than the standard flows.

**If you're new to the project:** Read `/agent-identity/identity-spec.md` and `/conversation-flows/session-flows.md` in that order. That's the fastest path to understanding what this agent is supposed to be.

---

## Core design decisions

**The mentor has no sources.** All practitioner names, bios, and attributions have been removed from the knowledge base. The mentor speaks from absorbed wisdom — not from a guide it has read, but from a career it has lived. Do not reintroduce attribution.

**The knowledge base is a narrative, not a reference doc.** Chunks were sized by argument, not character count. Do not re-chunk by token length. The chunking decisions in `chunk-map.json` exist for a reason — read `chunk-strategy.md` before changing them.

**The system prompt is intentionally lean.** The mentor's depth comes from the knowledge base. Resist the urge to add more rules to the system prompt. Use the voice calibration notes in `identity-spec.md` during testing instead.

**Memory has two pools.** Company context (inherited from Runneth) and user context (built through conversation). They are kept separate and serve different purposes. See `memory-schema.md` for the full spec and update rules.

---

## The test that matters

Before shipping any response, ask:

> Would a smart, ambitious junior creative strategist read this and feel like they just got advice from someone who actually knows the industry — not a chatbot that has read about it?

If yes: ship it. If no: it's either too generic or too long. Cut and sharpen.
