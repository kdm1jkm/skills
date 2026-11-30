---
name: context-handoff
description: Create a structured Markdown handoff that preserves project state, changes, decision rationale, open questions, and the exact next step across AI sessions. Use when the user asks to save context, write a handoff, or resume work in a new session, or when a session is wrapping up or nearing its context limit.
---

# Context Handoff

When triggered, generate a structured session handoff document — a `.md` file that gives the next AI context window everything it needs to continue a project without losing any history, rationale, or intent.

## When to Trigger

Activate this skill when the user says things like:

- "make a handoff"
- "create a context file"
- "save context"
- "write a handoff doc"
- "document what changed and why"
- "I'll continue this tomorrow"
- "summarize what we did for next session"
- "let's pick this up later"
- "pass context forward"
- "write up the session"

Also trigger **proactively** when:
- The session appears to be wrapping up naturally
- Context window utilization is running high and there's still meaningful work ahead

## Core Philosophy

The handoff document has one job: **make the next AI instance feel like it was in the room the whole time.**

It must capture:
1. **What the project IS** — purpose, architecture, tech stack, decisions already locked in
2. **What existed BEFORE this session** — the baseline state
3. **What changed DURING this session** — specific files, components, logic, config
4. **WHY each change was made** — the reasoning, not just the diff
5. **What was NOT changed and why** — rejected approaches, deferred work
6. **Unresolved decisions or open questions** — things still in flight
7. **What to do NEXT** — a clear, specific starting point for the next session

## Step 1: Gather Context

Before writing, reconstruct the full session picture from these sources:

**From conversation history:**
- What was the stated goal or problem at the start?
- What approach was chosen, and were alternatives discussed?
- What was built, changed, or deleted?
- Were there any pivots or "actually, let's do it this way" moments?
- What explicit decisions did the user make?
- What did the user push back on or reject?
- What's unfinished or explicitly deferred?

**From the filesystem (if accessible):**
- List files created or modified this session
- Note any files deleted or moved
- Check for config files, environment files, schema files — these are high-value context

**From the user directly (ask only if unclear):**
- "What's the name / codename of this project?"
- "Is there anything important from before this session I should include?"
- "What's the most critical thing the next AI needs to know that we didn't say explicitly?"

> Don't ask more than 2–3 targeted questions. Infer from conversation where possible. If something is unclear, make a reasonable inference and flag it as an assumption in the document.

## Step 2: Document Structure

Produce a document with all of the following sections:

| Section | Purpose |
|---|---|
| **Project Snapshot** | One-paragraph summary of what this project is and what it's trying to accomplish |
| **Tech Stack & Architecture** | Languages, frameworks, infra, key design patterns in use |
| **Session Overview** | High-level summary of what this specific session accomplished |
| **Pre-Session State** | What existed / what was true before this session started |
| **Changes Made** | Structured log of every meaningful change |
| **Decision Log** | All notable decisions made, with rationale and alternatives considered |
| **Deferred / Not Changed** | What was explicitly left alone and why |
| **Open Questions** | Unresolved decisions, things still in flux |
| **Known Issues / Risks** | Bugs, tech debt, things to watch |
| **Next Session Starting Point** | Exactly where to pick up — specific task, file, or question |
| **Key Files Reference** | Quick inventory of important files with one-line descriptions |
| **Assumptions Made This Session** | Any inference made that the next instance should verify |

## Step 3: Change Entry Format

The **Changes Made** section is the most important. Every change entry must follow this format:

```markdown
### [Component or File Name]
**What changed:** [Concrete description — what specifically was added, removed, or modified]
**Why it changed:** [The actual reason — the problem it solved, the tradeoff chosen, the user's explicit instruction]
**Original state:** [What it was before, if relevant]
**Impact:** [What this change affects downstream — other files, behaviors, user flows]
**Approach considered but rejected:** [If any — and why it lost]
```

Do NOT write vague entries like "Updated the auth module."

Write entries like this instead:
> **What changed:** Replaced JWT validation middleware with a stateless HMAC signature check on all `/api/v2` routes
> **Why it changed:** User flagged that the JWT approach required a Redis session store that wasn't ready to provision; HMAC check keeps the app stateless with no infra dependency
> **Original state:** `authMiddleware.js` used `jsonwebtoken` library with 1hr expiry and Redis blacklist
> **Impact:** Removes `ioredis` dependency from the project entirely; `authMiddleware.js` is now ~60 lines instead of 140

## Step 4: Decision Log Format

Every meaningful fork in the road — even informal ones — gets logged:

```markdown
### Decision: [Short title]
**Chose:** [What was decided]
**Rationale:** [Why this option won]
**Alternatives considered:** [What else was on the table]
**Who decided:** [User direction / Collaborative / AI recommendation accepted]
**Revisit if:** [Conditions under which this decision should be reopened]
```

## Step 5: Next Session Starting Point

This section must be **specific and actionable**. Not "continue building the app." Instead:

> **Start here:** Open `src/api/routes/fleet.js`. Add the `PATCH /vehicles/:id/status` endpoint. The data model is finalized (see `schema/vehicle.sql` — `status` enum added this session). Follow the same pattern as `POST /vehicles` on line 47. Auth middleware is already wired on all `/api/v2` routes. Open question before starting: confirm whether status changes should emit a webhook event or just update DB silently — user was undecided.

## Step 6: Output the File

- **Filename:** `handoff-[project-name]-[YYYY-MM-DD].md`
- **Tone:** Written to another AI instance — precise, technical, no fluff
- **Length:** As long as it needs to be. Do not truncate to save space. Completeness is the value.
- Save to the working directory or wherever the user specifies.
- Present the file when done.

## Step 7: Offer a Context Loader Prompt

After generating the file, offer this optional block the user can paste at the top of their next session:

```text
You are continuing work on [Project Name]. The attached handoff document contains the full context
from the previous session — project state, all changes made, and the rationale behind them. Read
it completely before responding. Start from the "Next Session Starting Point" section unless I
direct you otherwise. Ask me to clarify anything flagged as an open question before proceeding.
```

Customize it with the actual project name.

## Quality Checklist

Before finalizing, verify:

- [ ] Every change has a **why**, not just a **what**
- [ ] Rejected approaches are documented
- [ ] Open questions are specific enough to act on
- [ ] "Next Session Starting Point" names a specific file, line, or task
- [ ] No rationale is left as "as requested" — capture *why* the user requested it, if known
- [ ] Assumptions are flagged explicitly, not buried
- [ ] The document could orient an AI instance that has never seen this project before

## Edge Cases

**Exploratory session / no code produced:**  
Still produce the document. The Decision Log and Open Questions sections carry the value. Document exploration paths and why they were abandoned.

**Session 1 / brand new project:**  
"Pre-Session State" = "Project did not exist." Focus on capturing founding decisions — why this stack, why this approach, what the project is trying to do and for whom.

**No file system access:**  
Work entirely from conversation history. Note in the document that file-level details are inferred and should be verified.

**Multiple parallel workstreams:**  
Group changes by workstream, not chronologically. Chronology lives in the Decision Log.

## Output Template

```markdown
# Context Handoff: [PROJECT NAME]
**Session Date:** [YYYY-MM-DD]
**Prepared by:** [AI model / version if known]
**Session #:** [N, if tracking]
**Previous Handoff:** [filename, or "None — this is session 1"]

---

## Project Snapshot

[One paragraph. What is this project, what problem does it solve, who is it for, and what is the current development phase?]

---

## Tech Stack & Architecture

**Language(s):**
**Framework(s):**
**Database:**
**Infrastructure:**
**Key Libraries:**
**Auth:**
**Notable Patterns:**

**Architecture Notes:**
[High-level architectural decisions the next instance should understand before touching code]

---

## Session Overview

**Primary goal this session:**
**Outcome:**
**Key accomplishments:**
-

---

## Pre-Session State

**Working before this session:**
-

**Known issues coming in:**
-

**Explicitly out of scope coming in:**
-

---

## Changes Made This Session

### [Component / File Name]
**What changed:**
**Why it changed:**
**Original state:**
**Impact:**
**Approach considered but rejected:**

---

## Decision Log

### Decision: [Short descriptive title]
**Chose:**
**Rationale:**
**Alternatives considered:**
**Who decided:**
**Revisit if:**

---

## Deferred / Not Changed

| Area | Why Left Alone |
|---|---|
| [Component/file] | [Reason] |

---

## Open Questions

| # | Question | Context | Urgency |
|---|---|---|---|
| 1 | | | High / Medium / Low |

---

## Known Issues & Risks

| Issue | Severity | Notes |
|---|---|---|
| | | |

---

## Next Session Starting Point

**Start here:**
[Exact, specific task — file, function, feature, or question]

**Before starting, confirm:**
-

**Don't touch yet:**
-

---

## Key Files Reference

| File/Path | Purpose | Modified This Session |
|---|---|---|
| | | Yes / No |

---

## Assumptions Made This Session

| Assumption | Basis | Verify By |
|---|---|---|
| | | |

---

## Context Loader Prompt

Paste this at the start of your next session along with this file:

> You are continuing work on **[PROJECT NAME]**. The attached handoff document contains the full project context — architecture, all changes made in the previous session, and the rationale behind each decision. Read it completely before responding. Begin from the **Next Session Starting Point** section unless I direct you otherwise. Surface any open questions before proceeding with implementation.
```

## Credits

Adapted from [context-handoff — LLM Skill Prompt](https://github.com/tuckerhemphill/context-handoff/blob/main/context-handoff-skill.md) by [Tucker Hemphill](https://www.tuckerhemphill.com). The original author permits forking, adapting, and sharing.
