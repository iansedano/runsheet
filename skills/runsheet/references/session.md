# Sessions

Supporting detail for the runsheet skill: the reasoning behind session sizing, the full session-type taxonomy, and example sessions.

## Session Size

A session is a single context window which maxes out around the 150k token mark, but should ideally stay around 60-90k tokens.

A session can take between 15 minutes and 90 minutes, mimicking the human ultradian rhythms of high focus. For highly analytical tasks, that might be reduced to 60 minutes.

In terms of lines of code (LOC), 400 is the maximum for a single sitting. 200-400 over 60 minutes can be considered a sweet spot. In terms of words of prose, within 60 minutes, typical maximum is around 12-15k words. But for editing and reviewing, which is mainly what sessions will require, that tops out at 3-6k words. But sessions should aim to stay well below those limits, as various sessions will typically be completed back-to-back.

Task Type,15-Min Quick Session,60-Min Deep Session,Max Limit (Before Fatigue)
Code: Deep Review,50 – 100 lines,200 – 400 lines,~400 lines
Code: AI Co-authoring,50 – 100 lines,200 – 400 lines,~400 lines
Prose: Light Reading,"~3,500 words","~14,000 words",Highly variable
Prose: Deep Editing,"750 – 1,500 words","3,000 – 6,000 words","~6,000 words"
Prose: AI Co-authoring,250 – 500 words,"1,000 – 2,500 words","~4,000 words"

The ideal is **one** of these per session:

- 50-100 LOC
- 500-1000 words

But discuss with the user when classifying and planning sessions.

## Session type

Different sessions have different requirements and outputs. Some are Human in the Loop (HITL) and some are "away from keyboard" (AFK). Here are some examples:

- Research (AFK): Lots of reading, summarizing and general reconnaissance and information gathering.
- Prototype (HITL): Sometimes you just need to build a throwaway thing to grasp the details. This should be built interactively and the result should be a prototype on a throwaway branch or just a copy somewhere, and a short report with the findings. The key output is the report with the findings, as LOC may need to be much higher than what can be reviewed.
- Grilling (HITL): An intense Q&A session used to gather decisions and context from the user. The agent asks one question at a time, resolving open questions and ambiguities before moving on.
- Task (HITL/AFK): Something concrete to be done that is relatively unambiguous, but can involve making decisions, finalizing those, and building something based on those decisions. For instance, "Look into uploading strategies and create a short script based on that".

This list is not exhaustive or prescriptive. Not every task requires a type. But some indication of what kind of work is involved, how big the session is, and what the general goal is should be included.

## Example Sessions

These are example sessions, but not format examples, just brief descriptions of the task with the rationale for why it deserves a session.

- Small agent, S, AFK, get description for TICKET-001 from Jira, put it into a document.
  - Rationale: Fetching via MCP or CLI quickly eats into context windows, the only necessary context is the content of the ticket, if there was an auth error and various retries, it's irrelevant to the larger task.
- Research techniques for upload, M, AFK
  - Rationale: This could involve multi codebase investigations, where a lot of context has to be distilled. Based on the work of this session, more sessions might be required, or requirements could change.
- Implement basic upload, L, HITL
  - Rationale: Get a minimal working version of the feature working. It should validate the assumptions. Similar to a prototype but it will probably be the basis for the final implementation.
- Review basic upload, M, HITL
  - Rationale: Based on the review, more sessions might be added to fix or overhaul or refactor parts of the code.
- Tests for upload, M, HITL
  - Rationale: A testing strategy has to be proposed, discussed, confirmed, and executed.
