# The 9 parts of an AI feature PRD

> **Source:** [LinkedIn post by Aman Goyal](https://www.linkedin.com/posts/amangoyal99_9-parts-of-an-ai-feature-prd-that-engineers-share-7534665359887433728-37rl/) (December 2026)
> **Saved:** 5 December 2026
> **Why it's here:** a checklist for writing specs for AI features. It also works as a template when asking Claude Code to interview me into a `SPEC.md`.

![9 parts of an AI feature PRD (infographic by Aman Goyal)](images/ai-feature-prd-9-parts.png)

_Infographic © Aman Goyal, from the post above._

## Core idea

A PRD for an AI feature has to say more than **what to build**. It also has to say **what "good" looks like** and **what happens when the AI is wrong**. Traditional PRDs rarely cover the second and third parts.

## The 9 parts

| # | Part | What to pin down | Example from the infographic |
|---|---|---|---|
| 1 | **Problem** | One real user pain, backed by evidence (tickets, interviews, usage data). Answer *why now?* and *why AI?* | One pain, real proof |
| 2 | **User** | Persona, the job to be done, when it happens, today's workaround, how painful it is | Who, when, and what job |
| 3 | **Success metric** | One north-star number (task success) and supporting ones (adoption, quality, retention). Add a counter-metric you must not break, such as cost | One number you'll move |
| 4 | **Eval set** | Golden set, edge cases and red-team cases, scored **before** launch. Loop: run the model, score, fix the prompt, repeat until it passes | ~100 real cases |
| 5 | **Guardrails** | What must never ship: PII leaks, prompt injection, toxic or off-policy output. Use input and output checks around the model | What must never ship |
| 6 | **Fallback** | What to do when the model isn't confident: retry with a cheaper model, a rules-based reply, or hand off to a human | What happens when AI is wrong |
| 7 | **Cost ceiling** | A maximum cost per task, across input, output, tools and retries. Levers: cache repeats, try a small model first, trim context | e.g. max $0.05 per task |
| 8 | **Latency budget** | A P95 target split by step (retrieval, tools, model, render). Stream the first token so it feels instant | P95 3 s = retrieval 0.6 + tools 0.4 + model 1.8 + render 0.2 |
| 9 | **Launch gate** | Evals pass, guardrails tested, cost under cap, latency in budget. PM, engineering and legal sign off together. Ship to ~5%, watch, then widen, or hold and fix | No pass, no launch |

## Insights from the comments

- Put the **evaluation criteria in the PRD itself**. It removes ambiguity about what "good" means.
- **Validate the problem before deciding AI is needed.** Not every problem needs an AI solution.
- Agreeing on a **latency budget** up front heads off product-vs-engineering disputes later.
- **Cost ceilings** are easy to forget until usage scales.
- Build the **golden dataset before development** starts, so there's a baseline from day one.
- Add a part on **missing data**: say what the feature does when an input is absent, for example no penalty plus a follow-up question for a human.

## How this connects to spec-driven development

The 9 parts fit the SDD workflow on the [main page](../index.html):

| SDD stage | PRD parts that feed it |
|---|---|
| **Specify** (what and why) | 1 Problem, 2 User, 3 Success metric |
| **Constraints and acceptance criteria** | 5 Guardrails, 7 Cost ceiling, 8 Latency budget, plus missing-data behaviour |
| **Verification** (the check the agent runs) | 4 Eval set: a pass/fail check an agent can loop on |
| **Failure handling** | 6 Fallback |
| **Review gate before rollout** | 9 Launch gate |

## Using it with Claude Code

When building an AI feature, ask Claude to interview you into a `SPEC.md` that covers all nine parts plus missing-data behaviour. Then:

- Turn **part 4** into a runnable eval script, so Claude has a pass/fail check to loop on.
- Turn **parts 5, 7 and 8** into tests or assertions, not just prose.
- Have a separate reviewer subagent check the diff against the spec, as the **part 9** gate.

## Related

- [Spec-Driven Development (main page)](../index.html)
- [claude-concepts](../../claude-concepts/README.md)
