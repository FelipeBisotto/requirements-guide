# Where values come from

> **No number without an origin.** If nobody can say why a value is there, it is not a requirement yet. It is a guess with a unit.

## Valid origins

| Origin | Use it when | What to record |
|---|---|---|
| **Stakeholder decision** | Someone with the authority accepts the consequence | Name, date and the reason, not only the value |
| **Measurement** | A current system, process or prototype can be observed | What was measured, when, how, and the result |
| **Law, contract or standard** | An external rule applies to you | Document, version and clause |
| **Published research** | The value depends on people or physics, not on your business | Source, link, and the conditions of the study |
| **Calculation** | It follows from other values | The formula, and the origin of each input |

"Industry standard", "best practice" and "it sounds reasonable" are not origins. Ask which document, or who decided.

A test value also needs a reason. Good ones are the limit itself, the values on each side of it, and the smallest case that can fail.

## Record it

| Value | Meaning | Origin | Evidence | Confirmed by |
|---|---|---|---|---|
| `[peak users]` | Most people connected at once | Measurement | Access log of the busiest day | |

## When there is no origin yet

1. Write a named field in square brackets, such as `[peak users]`, or `[TBD: peak users]` in your own specification.
2. Add an open item with a person and a date.
3. Do not fill it in to make the document look finished.

If you need a number to start a conversation, call it a **proposal**, and say what it is based on.

## How this guide uses values

Fields in **[square brackets]** are values that you must supply. This guide does not suggest an amount, because it does not know your product. Where a real number appears, it has a published source, a calculation shown on the page, or a stated reason.

## Published reference values

These can support a decision. None of them is an obligation for your product, and each one has a scope.

| Value | What it means | Scope and caution | Source |
|---|---|---|---|
| 0.1 s | A response feels instantaneous | Limit of human perception, for direct interaction | [Nielsen Norman Group](https://www.nngroup.com/articles/website-response-times/) |
| 1 s | The user's flow of thought is not interrupted | The user still notices the delay | Same |
| 10 s | The user's attention is kept | Beyond it, people start to think about other things. It is an outer limit, not a goal | Same |
| 2.5 s or less, at the 75th percentile | "Good" loading of the main content of a web page (Largest Contentful Paint) | Web pages, measured with real visits | [web.dev](https://web.dev/articles/defining-core-web-vitals-thresholds) |
| 200 ms or less, at the 75th percentile | "Good" response to interaction (Interaction to Next Paint) | Web pages, measured with real visits | Same |
| 24 h or less | Overall time before a user must authenticate again, at assurance level AAL2 | Recommendation written for US federal services. Check if it suits your risk | [NIST SP 800-63B-4](https://pages.nist.gov/800-63-4/sp800-63b/aal) |

Check the source again before you use a value, because these documents are updated.

## Useful calculations

**Availability from tolerable downtime**

```
availability (%) = 100 x (1 - tolerable hours offline / hours in the period)
```

Ask for the hours, which people can judge. Then calculate the percentage, which they usually cannot.

**Data volume from activity**

```
records at the end = records today + (new records per day x days in the planning period)
```

Take the daily figure from a measurement. Take the planning period from a decision with a reason, such as the end of a contract or a legal retention period.
