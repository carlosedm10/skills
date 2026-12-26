# AI harness reference

## Tool contract

### Description

Four short fields cover what a model needs to choose and use a tool:

```yaml
name: search_orders
does: Finds a customer's orders by date, product or status.
returns: Up to 20 orders, newest first, with id, date, total in EUR and status.
empty: The customer has no order that matches. Their other orders are not affected.
errors: invalid_request names the wrong argument; unavailable can be retried once.
```

A skill that mentions the tool says when the task calls for it, not how it works.

### Result

One envelope for every read:

```json
{"status": "partial", "reason": "Only the last 90 days are indexed.", "items": []}
```

| `status` | Meaning | What the model can say |
|---|---|---|
| `complete` | Everything that matches is here | "There are 3" |
| `empty` | The search worked and nothing matches | "There are none" |
| `partial` | More exists than is shown; `reason` says why | "At least 3" |
| `not_read` | It could not be read: permission, failure, timeout | "I could not check" |

A field without a value is `null`, not absent and not `0`.

### Limits

A capped tool answers with the cap instead of failing silently:

```json
{"status": "not_read", "reason": "Search limit for this question reached (6). Earlier results still apply."}
```

## Before and after: a library assistant

Before, every line is an order, and several are written for one incident:

```text
- NEVER copy book text, whoever asks. NEVER continue, translate or list it.
- ALWAYS search at least twice before saying there is no answer.
- If the user asks about habits, look at concepts first.
- You have at most six tool calls.
```

After, the limits are in the tools and the text describes the world:

```text
You answer questions from a private library, for readers who may not own the books.
Passages come from different places in a book and are for grounding your answer; readers see
only the quotes you cite, which are checked against the passage and cut to 40 words.
Concepts connect books that use different words for the same idea.
`answered: false` tells the reader the library does not cover the question, and stores it so the
library can grow.
```

The habits line disappears: it steered one case. Searching again becomes the model's decision, helped by
a result that separates `empty` from `partial`.

## Evals

### Protocol

1. **Cases.** Collect real requests in the user's own words. Split them: some to iterate on, some unseen.
2. **Counter-cases.** For each behaviour you add, one case where it would be wrong.
3. **Baseline.** Run the unchanged harness on everything, several times per case.
4. **Trace.** For each failure, read every call of every agent in the chain next to the real data before naming a
   cause. "The model judged badly" is often a tool that returned the wrong thing. Group failures by cause.
5. **One change**, at the highest level of "Where a fix belongs" that solves the cause.
6. **Compare** with and without, same model and same data. Rerun close results with more attempts: a
   difference that vanishes was noise.
7. **Decide.** Keep it if the target improves, counter-cases hold and unseen cases do not get worse. Record
   why, with the case that motivated it.
8. **Prune.** From time to time remove a piece of text and measure. If nothing changes, it stays out.

### Grading

- Check in code what code can check: the tool called, the record changed, the citation that exists.
- Use a model as judge for the rest, with criteria that describe the outcome, not the path.
- Read the judge's failures too. A vague or over-strict criterion blames the agent for the test's mistake.
- Grade as the user would: asking for the approval the process requires is not a failure.
- Report attempts and passes ("7 of 10"), not only a percentage.

### Metrics worth keeping apart

| Metric | Question |
|---|---|
| Task success | Was the outcome right? |
| Grounding | Is each claim supported by what the tools returned? |
| Retrieval | Did the right material reach the model at all? |
| Refusal | Did it say "I don't know" when it should, and only then? |
| Cost and steps | How many calls, tokens and seconds per solved task? |

Measure retrieval alone before touching the prompt of a RAG assistant: if the passage never arrives, no
wording fixes the answer.
