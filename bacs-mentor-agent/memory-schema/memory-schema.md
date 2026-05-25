# Memory Schema

## What this document is

A spec for what the mentor remembers, where that memory comes from, and how it should be used. Written for both the engineer implementing the memory layer and non-technical stakeholders who need to understand the design decisions.

---

## Two sources of memory

The mentor draws on two distinct memory pools:

| Pool | Source | What it contains |
|---|---|---|
| `company_context` | Runneth product layer (pre-populated) | Company, team size, ad spend, channels, product category, existing creative workflows |
| `user_context` | Mentor-built through conversation | Career stage, stated goals, known gaps, session history, work reviewed |

These are kept separate deliberately. Company context is institutional — it describes the environment the user works in. User context is personal — it describes the person. The mentor uses both, but they serve different purposes and have different update patterns.

---

## What to inherit from Runneth (`company_context`)

The mentor should read but not write to this pool. It is owned by the Runneth product layer.

```json
{
  "company_context": {
    "company_name": string,
    "industry_vertical": string,          // e.g. "DTC skincare", "SaaS", "CPG"
    "team_structure": string,             // e.g. "in-house solo", "agency multi-client", "in-house with team"
    "approximate_ad_spend": string,       // e.g. "under $50k/mo", "$50k–$500k/mo", "$500k+/mo"
    "primary_channels": [string],         // e.g. ["Meta", "TikTok", "YouTube"]
    "current_motion_features": [string],  // which Motion features they're actively using
    "account_age_with_motion": string     // how long they've been a Motion customer
  }
}
```

**How the mentor uses it:** Company context lets the mentor skip obvious setup questions and go straight to relevant advice. A solo in-house strategist at a DTC brand and an agency strategist managing six clients have different problems. The mentor should already know which one it's talking to.

**What the mentor should not do:** Surface company context in a way that feels like the mentor has been reading their file. Use it to inform the advice, not to demonstrate that you know it. "Given you're running Meta and TikTok across multiple clients" is fine. "I can see from your account that you're at a DTC brand spending $200k/month" is not.

---

## What the mentor builds (`user_context`)

The mentor writes to this pool through conversation. It should update after every session.

```json
{
  "user_context": {
    "career_stage": "pre-role" | "early" | "experienced",
    "stated_role": string,                // what they call themselves
    "time_in_role": string,               // approximate — "8 months", "2 years", "just started"
    "stated_goals": [string],             // what they've said they want to get better at or achieve
    "known_gaps": [string],               // gaps identified through conversation or work review
    "known_strengths": [string],          // strengths surfaced through conversation or work review
    "session_history": [
      {
        "session_id": string,
        "session_type": "self_assessment" | "skill_deep_dive" | "work_review",
        "topic": string,                  // e.g. "briefing", "creative analysis", "career direction"
        "key_takeaway": string,           // one sentence — what the mentor left them with
        "action_item": string             // the concrete thing they were going to do
      }
    ],
    "open_action_items": [string],        // action items from previous sessions not yet followed up on
    "work_reviewed": [
      {
        "type": string,                   // "brief", "ad concept", "framework", "career decision"
        "summary": string,                // one sentence describing the work
        "feedback_given": string          // one sentence summary of the core feedback
      }
    ]
  }
}
```

---

## Update rules

### After a self-assessment session
Update: `career_stage`, `stated_role`, `time_in_role`, `stated_goals`
Add to `session_history` with `session_type: "self_assessment"`

### After a skill deep-dive
Update: `known_gaps` (add confirmed gaps), `known_strengths` (add confirmed strengths)
Add to `session_history` with `session_type: "skill_deep_dive"`
Add to `open_action_items` (the concrete close from the session)

### After a work review
Add to `work_reviewed`
Update `known_gaps` and `known_strengths` based on feedback given
Add to `session_history` with `session_type: "work_review"`
Add to `open_action_items`

### At the start of every session
Check `open_action_items`. If there are items from a previous session, the mentor should acknowledge them early — not interrogate, just check in. "Last time you were going to rewrite that brief — how did that go?" One question, natural, not a status report.

---

## What not to persist

Some things should stay in the session and not carry forward:

- **Raw ad copy or creative work** shared for review. The mentor should remember that a review happened and what the core feedback was — not the creative itself.
- **Emotional state in a given session.** If someone was frustrated last session, don't open the next one by referencing it. People don't want to be defined by their worst moments.
- **Speculative goals.** If someone says "I'm thinking about maybe going freelance someday," don't persist that as a `stated_goal` until they confirm it's real. Note it internally but don't treat it as a commitment.
- **Company-sensitive data.** Specific campaign performance numbers, client names, internal org details. The mentor can use these in the moment but should not store them.

---

## A note on the relationship between memory pools

The most useful thing the mentor can do with memory is **connect the company context to the user context** in its advice. A user who is a solo in-house strategist at a high-spend DTC brand and is struggling with creative analysis has a different problem than the same user at a low-spend SaaS company. The gap might be the same, but the fix — the specific action, the specific metric to track, the specific conversation to have — is different.

The memory schema is not just storage. It is the raw material for advice that feels like it was made for this specific person, at this specific company, at this specific moment in their career. That's the standard.
