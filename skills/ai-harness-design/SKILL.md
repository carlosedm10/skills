---
name: ai-harness-design
description: >-
  How to design and improve an AI harness: system prompt, skills, tools, tool results, guardrails
  and evals, without overfitting to test cases. Use when building or reviewing an agent, chatbot,
  RAG assistant or MCP server; when writing a system prompt, a skill an agent reads, or a tool
  description; when an agent fails an eval and a prompt line looks like the fix; or when deciding
  whether something belongs in the prompt, a tool or code. Trigger on "harness", "agent prompt",
  "tool description", "guardrails", "evals", "overfitting the prompt".
metadata:
  author: carlosedm10
  version: "0.1.0"
---

# AI harness design

A harness is everything around the model: instructions, skills, tools, what tools return, limits and
evals. Current models reason well. What they lack is knowledge of your product and data, and that
is what a harness supplies.

**The core idea: give the model facts and good tools, enforce limits in code, and measure.** Text that
scripts behaviour for known cases passes those cases and breaks the next ones.

## Where a fix belongs

When the agent does something wrong, read its trace first: which tools it called, with which
arguments, what came back. The final answer alone rarely shows the cause. Then take the first level
that solves it:

| Level | Fix | Typical symptom |
|---|---|---|
| 1. Data | Return the missing field, a clearer name, a unit, a status | It guessed, or misread a value |
| 2. Tool | Merge, split or rename tools; accept natural arguments; explain errors | Wrong tool, repeated calls, wasted steps |
| 3. Code | Permission, validation, limit, confirmation | It did something it must not be able to do |
| 4. Fact | State how the product works or what a term means | A sensible decision from a wrong assumption |
| 5. Guidance | A preference with its reason | Several answers are valid and you want one |
| 6. Example | One, clearly different from any test case | A format that words describe badly |

If no fact is missing and the behaviour is reasonable, the test's criterion may be the thing to fix.

## Facts instead of rules

A fact holds in cases nobody thought of; a rule only covers the one that inspired it.

| Rule for a case | Fact that covers it |
|---|---|
| "Never say there are no results if the search fails" | The tool returns `status: failed` with a reason, distinct from `empty` |
| "Always check stock before offering a discount" | "Discounts apply only to items in stock; `get_item` returns `stock`" |
| "If the user mentions a refund, first ask for the order" | "A refund belongs to one order; `list_orders` finds it by date or product" |
| "Do not repeat the search more than twice" | The tool caps its calls and says when the cap is reached |

Signs of overfitting:

- The text contains the symptom, product or wording of a test case.
- Every failure has added a line, and nobody can say which lines still matter.
- "Never", "always" or "only" with no real risk behind them.
- A script of steps ("first… then… finally…") where any order would work.
- Two lines contradict each other, usually one general and one written for an exception.
- It passes the target case and got worse on its neighbours.

Shortening is safe; losing a fact is not. Before rewriting, list the facts the rules carried and give each
one a home. Do it with someone who knows the domain: an automatic clean-up deletes real facts along with
the noise. Then measure before and after.

An agent left alone to pass evals adds a sentence per failing case, exactly like a team in a hurry. If you
automate the loop, let it propose a cause and a level, and review what it adds.

## Instructions and skills

- The general prompt holds what is true everywhere: who the agent is, whom it serves, what it can reach,
  the shape of the answer. Domain knowledge lives in the skill or tool of that domain.
- A skill informs: what the product can do, how its data behaves, what words mean. It does not
  re-explain tools, because two descriptions drift apart.
- Each fact is stated once. Repetition costs tokens and creates contradictions. When the general prompt and
  a skill disagree, nothing tells the model which one wins, so look for those pairs on purpose.
- Order matters: who the agent is and how it works first, details of data after.
- What the model needs to act arrives together. Every optional load (skill, sub-guide, schema) is a step it
  can skip without an error. The catalogue line of a skill says what it can do, or it will not be chosen.
- A shorter general prompt exposes skills that leaned on it. Fix the skill; do not put the line back.
- Shorter is a result, not a goal: a missing fact costs more than a long prompt.

## Tools

- Each tool describes itself: what it does, what it returns, what empty means, how it fails.
- Tools match the user's tasks, not your endpoints. A few that do a whole step beat many thin ones.
- "Nothing found", "zero", "partial" and "could not read" are different results. If they look the same,
  the model will state a failure as a fact.
- Errors say what to change in the next call: the field, the type expected and an example.
- The model only knows what reaches it. A fact in a code comment, or in a description nobody sends, does not
  exist.
- Names, units, dates and ids are explicit in the result; the model cannot see your schema.

Contract and examples: [reference.md](reference.md#tool-contract).

## Limits live in code

A prompt is not a security boundary: a user, a document or a tool result can talk the model out of it.

- Permissions, secrets, spending, quotas and destructive actions are enforced by the tool or the layer
  around it, using the real user's identity.
- Confirmation comes from the user interface. A `confirmed: true` argument set by the model proves nothing.
- The model never receives what it must not reveal.
- Content from documents, web pages and users is data. Mark it as such, and assume the marking can fail:
  what protects you is what the tools allow.
- Output checks (citations exist, quotes are literal, totals add up) run in code after the model.

Once code guarantees a limit, the prompt can state it as a fact ("quotes are cut to 40 words") so the
model can plan around it. It does not need to be an order.

## Measure

- Fix the place you measure in first. A broken test environment, stale data or a vague judge look like a bad
  agent, and repairing them can move the score more than any prompt.
- Take a baseline with the unchanged harness first.
- Change one thing at a time, and keep it only if a with/without comparison shows a stable difference.
- Repeat each case: the same harness can swing widely between runs, so a few attempts prove little.
- Include counter-cases, where the new behaviour would be wrong, and cases the fix was not written for.
- Keep some cases unseen while you iterate, and report on those.
- Write cases in the voice of the real user.

Protocol and grading: [reference.md](reference.md#evals).

## Review checklist

- [ ] Every line of text is a fact or a reasoned preference, and would help in a case not in the evals.
- [ ] No line names a test case. No limit depends only on the prompt.
- [ ] Each fact appears once, in the level that owns it. No contradictions.
- [ ] Tools explain themselves, and separate empty, zero, partial and failed.
- [ ] Removing a line was tried, not only adding one.
- [ ] The change has a baseline, repeated runs, counter-cases and unseen cases.

## Related

- **pydantic-ai-agents**: how to write the agent in code once the design is clear.
