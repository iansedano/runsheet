# runsheet

A flexible, composable building block for agent context, based on planning agent _sessions_.

## The Issue

Sometimes you want to carry context across to another session, or maybe you plan on doing various sessions.

You could create a handoff document, but if the work spills over into multiple sessions, you end up with a selection of handoff documents that can confuse your agent.

You could rely on newfangled memory systems - these can start well, but then end up chock full of irrelevant context if you're not careful.

You may also want to control your context window per session. Generally keeping sessions under 100k tokens improves performance, reduces hallucination, and is far more economical. But agents generally don't stop unless you tell them to, and handoff documents typically don't bound the work well.

## The Proposal

A runsheet is a straight-forward tool to help you control your sessions and persist important context as you go that is modelled around a single file and focussing the building block as the _session_.

For example, you may have started debugging something that you thought was a quick fix, but as you and your agent pull on different threads, you realize that it's much bigger than something you can fix this week, let alone in this session. There will be multiple parts to this work:

- Diagnosis
- Proposed fixes
- Fix
- Deployment
- Verification
- Close out

But diagnosing this particular bug won't fit into one session either. You'll need a session to hypothesize possible causes, and then investigate them each individually. For proposed fixes, you may want to implement all the propsed fixes to see which one is better. For the fix, it may just be one session, but you'll typically want to do the work and then have another session review it. And so on.

The runsheet skill will help you organize all this into _sessions_. Sessions are limited by constraints from both LLMs and humans:

- Model performance starts to degrade as soon as 50k tokens, even for those with context windows of 1M
- Human capacity to maintain focus is limited, often cited as being between 15 minutes and 90 minutes.
- Human capacity to review and comprehend material in one sitting is often cited to be between 150-300 lines of code or 500-1000 words of prose.

Using guidelines like these, an agent can help you design sessions that help you stay aligned with your agent.

## Flexibility and Composition

Even with some guidelines for planning sessions, it's possible to find out that one session is actually too small for the task you planned. Fortunately it's easy to tell the agent "Let's add another session to the runsheet to focus on X". Or vise versa, you could end up telling the agent "Let's do the next three implementation sessions in one go".

You can also have the agent run largely autonomously with a runsheet. For instance, if you have a bunch of research sessions that can run in parallel, you can ask the agent to coordinate subagents for those sessions. Or just "advance the runsheet as much as you can using subagents, and raise any surprises, decisions to make or blockers for the end".

You can set up your harness to have a hook to detect how many tokens are in the context window and emit a warning at 80k to start to wrap up the session, and another slightly stronger one at 100k, for example.

Other use-cases:

- For large and complex tasks, you can leverage sub-runsheets, coordinated by a main runsheet.
- Instead of "tickets", you could use runsheets as a "block of work".
- To learn a new skill, or program, you can set up a runsheet without any sessions pre-planned, and have the agent record what happened and what you learnt.
- For a runsheet that ended up collecting a lot of useful information and gotchas, you can ask to convert it to a reference document or an agent skill.

## Installation

```bash
npx skills add iansedano/runsheet
```

## References

- Chroma, Context Rot: How Increasing Input Tokens Impacts LLM Performance (2025) — trychroma.com/research/context-rot. Performance degrades as input grows, across ~18 models including frontier ones, and not as a fraction of the advertised window.
- Hsieh et al. (NVIDIA), RULER: What's the Real Context Size of Your Long-Context Language Models? — arxiv.org/abs/2404.06654 (2024). Effective context is well short of what's advertised
- Liu et al., Lost in the Middle: How Language Models Use Long Contexts — arxiv.org/abs/2307.03172 (2023, TACL 2024).
