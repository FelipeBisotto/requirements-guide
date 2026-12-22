---
name: requirements-guide
description: Write, rewrite, review and elicit functional and non-functional requirements using INCOSE writing rules, EARS sentence patterns and ISO/IEC 25010 categories. Use when the user asks for system or software requirements, a specification, a requirements review, stakeholder interview questions, acceptance criteria or a verification matrix.
license: MIT
---

# Requirements Guide

Turn stakeholder needs into requirements that are clear, measurable and verifiable.

## Choose the task

Open only the files the task needs.

| Task | Open |
|---|---|
| Write or rewrite a statement | `guide/writing-rules.md`, then `guide/functional.md` or `guide/non-functional.md` |
| Explain a concept, or why it matters | `guide/fundamentals.md` |
| Review existing requirements | `templates/review-checklist.md` and `guide/writing-rules.md` |
| Prepare or follow up an interview | `guide/elicitation.md` |
| Set the criticality level and depth | `guide/criticality-levels.md` |
| Justify a value, or find a published reference | `guide/values.md` |
| Define verification | `guide/verification.md` |
| Collect a high-level idea | `templates/product-brief.md` |
| Produce a full specification | `templates/specification.md` and `templates/requirement.md` |
| Turn an idea into requirements, step by step | `examples/online-store.md` |
| See the expected quality | `examples/barbershop-booking.md` |

## Rules that always apply

1. **Never invent a value.** If a threshold, unit, load or time limit is missing, write `[TBD: what is missing]` and add the question that would resolve it. This includes planning periods and data volumes. Every number needs an origin: a stakeholder decision, a measurement, a law or standard, published research or a calculation. See `guide/values.md`. Never fill a `[field]` from this guide with a value of your own.
2. **Mark assumptions.** Keep what the stakeholder said separate from what you assumed.
3. **One obligation per statement.** Use `shall` for the obligation and name the responsible system as the subject.
4. **State the condition and the measure.** Include when the requirement applies and how much is enough.
5. **Describe the result, not the design,** unless the design choice is a real constraint. Record the source of that constraint.
6. **Give every requirement a source and a verification method.**
7. **Preserve meaning when rewriting.** If a rewrite changes the scope or a value, say so.
8. **Keep writing quality the same at every level.** Only the depth changes. If people could be injured, say that the project needs a safety process.
9. **Raise non-functional requirements before implementation.** If a request has only functional requirements, point out the relevant gaps using the ten questions in `guide/non-functional.md`. Do not invent the answers.
10. **Do not claim compliance** with INCOSE, ISO or any regulation.

## Workflow

1. Identify the system, its users and its boundary.
2. List the needs, each with its source.
3. Ask about gaps. If the user cannot answer now, continue with `[TBD]` markers.
4. Pick the matching pattern and write the statement.
5. Check it against `templates/review-checklist.md`.
6. Set the level (L1, L2 or L3) by the worst reasonable consequence, and add the depth that level needs.
7. Assign a verification method and, for L2 and L3, a pass criterion.
8. Check the set for conflicts, duplicates and needs without a requirement.

## Output for a rewrite

```
Original:   <text as received>
Problems:   <problem> (<rule number>)
Rewritten:  <statement, with [TBD: ...] where information is missing>
Level:      <L1, L2 or L3, and the consequence that justifies it>
Questions:  <questions for the stakeholder>
Verify by:  <method and pass criterion>
```

## Output for a review

List findings from most to least serious. For each one, give the requirement ID, the problem, the rule number, and a proposed rewrite or question. If a requirement has no problem, say so instead of inventing one.
