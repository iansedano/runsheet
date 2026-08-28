---
name: runsheet
description: Use this skill to work with a runsheet — a living document that carries work state across sessions.
license: MIT
---

# Runsheet

A runsheet is the active working document for a large chunk of work — too large for a single agent session. Its main unit is the **session**, so a runsheet breaks the work into a series of sessions. It gives a cold-starting agent everything it needs to continue: what the work is, what's been done, and what's next.

The work ahead is too large, too ambiguous, and we don't have the capacity to resolve all decisions at the outset. Research sessions can be leveraged to answer specific questions that can lead to more sessions being planned. It's not known how many sessions will be required to complete the work. Sometimes one session becomes many. Sometimes many sessions can be completed in one. That's fine.

## Which path are you on?

Three ways to work with a runsheet, each needing a different depth of context:

- **Continue** an existing runsheet — the common case, needs the least. → follow the [Session Protocol](#session-protocol).
- **Create** a new runsheet — needs full context. → follow [Creating a runsheet](#creating-a-runsheet).
- **Edit** an existing runsheet — depth varies. → see [Editing a runsheet](#editing-a-runsheet).

## Session Protocol

Each session working from a runsheet follows this flow:

1. **Read** — load the runsheet, orient on scope and current state
2. **Propose** — identify the next step(s) and present to the user for approval
3. **Work** — execute the approved step(s)
4. **Update** — revise the runsheet to reflect what was done and what's next
5. **Handoff** — the updated runsheet is ready for the next session

The user drives approval between steps 2 and 3. Don't skip this — the runsheet captures intent, and the user confirms the agent's interpretation is correct.

## Creating a runsheet

Full-context path. To stand up a new runsheet:

1. **Break the work into sessions** — size each so it fits one context window. See [Session sizing](#session-sizing).
2. **Classify each session** — indicate its type, size, and goal. See [Session types](#session-types).
3. **Set up the document** — one overarching goal, the Scope/Done/Next/Context zones. See [Format](#format).

## Editing a runsheet

Depth depends on what you're changing:

- **Light** — updating a future session or revising Next/Context. Needs little beyond the runsheet itself.
- **Heavy** — inserting _new_ sessions mid-runsheet. Needs the full session-planning context ([Session sizing](#session-sizing), [Session types](#session-types)), same as creating.

## Session sizing

A runsheet breaks work into sessions. A session fits in one context window — ideally 60–90k tokens, ~150k max — and runs roughly 15–90 minutes. Aim for **one** reviewable chunk per session: 50–100 LOC _or_ 500–1000 words. Discuss sizing and classification with the user when planning. See [session.md](references/session.md) for the reasoning and detailed limits.

## Session types

Sessions differ in what they need/produce and whether they're Human-in-the-Loop (HITL) or away-from-keyboard (AFK). A rough, **non-exhaustive** taxonomy: Research (AFK), Prototype (HITL), Grilling (HITL), Task (HITL/AFK). Not prescriptive — introduce a new type when the work calls for it, and not every session needs one. See [session.md](references/session.md) for detail and examples.

## Properties of the Runsheet

- **Living** — updated every session, not written once
- **Self-compressing** — completed work gets summarized when it's no longer useful at full detail
- **Session-oriented** — designed to be loaded fresh each time
- **Bounded** — scoped to one overarching goal; when the work is done, the runsheet is complete and can be deleted
- **Ephemeral** — a working scratchpad, not a durable record. Other documents, logs, and notes must not reference the runsheet — its name, item names, session numbers, dates, or anything that depends on it. External docs point only at the underlying work (code, commits, tickets), never at the runsheet, which is compressed, renamed, edited, and deleted without warning.

## Format

A runsheet usually has a fixed name: `runsheet.md`. Optional frontmatter:

```yaml
---
type: runsheet
status: active
created: YYYY-MM-DD
updated: YYYY-MM-DD
---
```

### Structure

There is no rigid template — a runsheet evolves organically. But it typically has these zones:

**Scope** — what the work is and why. Stable across sessions. Brief enough that an agent grasps the goal in one read. If this is neatly summarized by another document, point to that one.

**Done** — compressed summary of completed work from the runsheet. Only enough detail to inform current decisions. This section shrinks as old work becomes irrelevant.

**Next** — what to do in the current or upcoming session. The directive part. Can be a checklist, prose, or a mix.

**Context** — anything the agent needs that isn't obvious from the codebase, workspace or supporting documents: constraints, decisions made, gotchas encountered, relevant links. Grows and shrinks as needed. If the context is available in another document easily retrievable, do not duplicate it, point to it.

The order and exact headings are flexible. What matters is that an agent can load it cold and within a few hundred tokens know: what is this, what's done, what's next, and where to find extra context if required.

## Compression

Anything that must outlive the work belongs in a real document — not the runsheet. The runsheet's job is cold-start continuity for the next session, nothing more.

Compression is ad-hoc, driven by judgment:

- When a section of "done" items no longer informs current work, summarize or remove
- When context accumulated in early sessions is now obvious or irrelevant, cut it
- When the runsheet is getting long enough to crowd out working context, compress
- If the runsheet has duplicate information available in other documents, link to that, unless the document is large, in which case a quick summary with a link is fine.

There's no formula. The principle is: **keep the runsheet as short as it can be while still enabling effective cold-start continuation.**

## When to Use vs. Not

**Good fit:**

- Multi-session bounded work (investigation, implementation, data gathering)
- Tasks where each session picks up where the last left off
- Work involving tools/MCPs where you want to track what's been fetched/processed
- Anything where a fresh agent needs to continue without re-deriving state

**Not needed:**

- Single-session tasks - unless very complex or where things need to be uncovered as you go, in which case a runsheet that starts as a single session can grow into many.
- Work fully captured by other docs (a plan that hasn't changed, a report being written)
- Ongoing unbounded concerns (use a reference doc instead)
