# Asking the right questions

A perfectly written requirement can still describe the wrong system. This page helps you find out what people need before you write.

## Before the interview

- Write one sentence that says what the system is for. Correct it with the stakeholder at the start.
- List who uses it, who pays for it, who supports it and who is affected by it. Someone is usually missing from this list.
- Look at what exists today: forms, spreadsheets, screens, complaints.
- Choose the three things you most need to learn.

## An interview script

Follow the order. Set the time according to the person's availability, and give most of it to *Today*.

| Order | Goal | Questions |
|---|---|---|
| 1 | Context | What is your role? What would make this project a success for you? |
| 2 | Today | Walk me through the last time you did this. Where did it go wrong? What did you do then? |
| 3 | Needs | What must be possible that is not possible today? Who else is affected? |
| 4 | Limits | What if it is slow, wrong or offline? What can never happen? |
| 5 | Close | What did I not ask? Who else should I talk to? May I send you my notes to check? |

Ask about the **last time**, not about what usually happens. A real case brings out the exceptions that a summary hides.

## Turn vague words into questions

| You hear | Ask |
|---|---|
| Fast | At what delay would you call us to complain? |
| Easy | Who has trouble with it today, and at which step? |
| Always | What about at night, during maintenance or without internet? |
| Everyone | Is there anyone who should not see this? |
| Usually | What happens in the other cases? How often? |
| Secure | What would be the worst thing to leak, and who would want it? |
| Automatic | What should the system do when it is not sure? |
| Real time | How old can the information be before you would make a wrong decision? |
| Like the old system | Which parts do you use? Which ones do you work around? |

## Find what nobody mentions

People describe the happy path. Ask about the rest:

- **Empty:** what does the first user see, with no data at all?
- **Limits:** what is the largest, the smallest, and the one just past the limit?
- **Repeated:** what if someone clicks twice?
- **Simultaneous:** what if two people do it at the same moment?
- **Late:** what if the answer arrives after we gave up waiting?
- **Undo:** what if it was a mistake?
- **End:** when is this data deleted, and who decides?

## Find the level

These questions help to set the [criticality level](criticality-levels.md):

- If this failed, how long would it take to cause real damage, and what would it cost?
- If it gave a wrong result, who would notice, and when?
- Could you undo the damage?

## Ask for the number and its reason

Do not put your own number in the question. "Is this many seconds OK?" invites a polite yes. Ask an open question, then ask where the answer comes from:

> "How long can it take?" → "[maximum wait]." → "What happens after that? How do you know?"

If the person has no idea, describe scenarios to compare. See [Where values come from](values.md). Mark the result as an estimate, with a name and a date to confirm it.

## Traps

| Trap | Instead |
|---|---|
| Leading: "You want a dashboard, right?" | "How do you find out that something is wrong?" |
| Accepting a solution: "I need a button to export" | "What do you do with the file afterwards?" |
| Two questions at once | Ask one, then wait. |
| Filling the silence | Wait. The person may add a detail. |
| Asking a user for a technical number | Describe scenarios from their work and let them compare. |

## After the interview

1. Write notes on the same day. Separate **what was said**, **what you concluded** and **what is open**.
2. Write each need in the stakeholder's language: *The `<role>` needs to `<goal>` so that `<reason>`.*
3. Send the needs back for confirmation.
4. Only then write requirements, using the [functional](functional.md) and [non-functional](non-functional.md) patterns.

Two stakeholders who disagree have not made your work harder. They have shown you a decision that someone must make. Record the conflict, find who has the authority to decide, and do not settle it alone.
