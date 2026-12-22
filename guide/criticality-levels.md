# Criticality levels

How complete does a requirement need to be? This page gives a simple answer for everyday software.

## The principle

> **Writing quality is constant. Depth scales with consequence.**

A clear sentence costs almost the same as a vague one, so every requirement deserves one. What costs time is everything around the sentence: fault cases, evidence and reviews. Spend that time where a failure would hurt.

Critical industries already work this way: the worse the consequence of a failure, the more evidence is demanded. The levels below borrow that idea. They are this project's own scheme, not a standard, and they are not equivalent to the levels of any standard.

## The levels

Ask: **if this requirement is not met, what is the worst thing that could reasonably happen?**

| Level | Worst reasonable consequence | Typical examples |
|---|---|---|
| **L1 Low** | Someone is annoyed. The main task still works. | Sort order, optional shortcuts, visual preferences |
| **L2 Medium** | A main task fails or gives a wrong result. It can be noticed and corrected. | Booking, search, reports, notifications |
| **L3 High** | Loss of money, exposure of personal data, a legal problem, or harm that cannot be undone. | Payments, access control, deletion of data |

**Beyond L3:** if someone could be injured or killed, stop using this scale. The project needs a safety process and qualified people.

### Three rules for choosing

1. **Judge the consequence, not the probability.** "It almost never happens" does not lower the level.
2. **When in doubt between two levels, pick the higher one** and record why.
3. **Level is not priority.** Priority says what to build first. A logo can be urgent and still be L1.

The same scale applies to functional and non-functional requirements.

## What each level needs

Each level includes everything from the level before it.

| | L1 Low | L2 Medium | L3 High |
|---|---|---|---|
| **Statement** | Follows the [writing rules](writing-rules.md) and can be verified | Same | Same |
| **Origin** | Source, and an [origin](values.md) for each number | + Rationale | + Evidence for each number |
| **Unhappy paths** | Optional | Main fault and boundary cases | Every identified fault, misuse, late or repeated event, and recovery |
| **Verification** | Method | + Pass criterion | + Tests for each unhappy path |
| **Review** | Author | Someone other than the author | Someone other than the author, and the stakeholder who carries the risk |
| **Open values** | May stay `[TBD]` until built | Closed before development starts | Closed before design starts |

## The same feature at three levels

A small shop sells online.

**L1.** One statement is enough.

> When an Order is created, the Store shall display the Share Order button on the Confirmation Page.

**L2.** Add the main fault.

> When the Customer submits a Valid Order, the Store shall create the Order within [maximum wait].
>
> If a product in the submitted Order is out of stock, then the Store shall reject the Order with a message that names the product.

**L3.** Look for each way it can go wrong.

> When the Customer confirms payment, the Store shall request one charge of the Order Total from the Payment Provider.
>
> If the Payment Provider returns no result within [payment timeout], then the Store shall set the Order to Payment Unknown.
>
> If the Payment Provider approves a charge for a Cancelled Order, then the Store shall request a full refund within [refund request time].

All of these sentences have the same quality. L3 simply has more of them, because more questions were asked.

## Is this overkill for a small system?

It would be, if every requirement were treated as L3. In most small systems only a few are. Classifying is quick, and it shows where a long conversation is worth having.

If everything ends up as L3, the consequences are probably being exaggerated. If nothing does, check payments, personal data, access and deletion again.
