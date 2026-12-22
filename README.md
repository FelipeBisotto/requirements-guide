# Requirements Guide

**Critical systems, such as aircraft, cars, trains and medical devices, depend on carefully written requirements. Why doesn't the software we use every day?**

A practical guide, with templates, worked examples and an AI agent, for writing requirements with the discipline of critical systems in projects that are not critical.

## Why this project exists

In an aircraft, a car's braking system, a railway signal or an insulin pump, a vague requirement can cost lives. That is why critical industries have their own standards, such as DO-178C for airborne software, ISO 26262 for road vehicles and IEC 62304 for medical device software. The goal is that each requirement has an identifier, a reason, a single meaning and a way to prove that it was met.

Now think of the software you used today: a store, a bank app, a booking page, a system at work. It often starts with "the system should be fast and easy to use". Nobody dies, so nobody insists. The team finds out what was missing when the last item is sold twice, a customer is charged twice, or the client says, "That is not what I meant."

This is a common problem. In a [survey of 228 companies in 10 countries](https://arxiv.org/pdf/1707.00144), incomplete or hidden requirements were the most cited requirements problem, named by 48 %.

So why do other systems not use the same methods? One fair reason is cost. Certification, independent reviews and formal evidence are expensive, and most products do not need them. But **a clear sentence is not the expensive part**. We gave up the writing together with the paperwork, and we did not have to.

This guide keeps the writing and leaves out the paperwork.

## What is INCOSE?

INCOSE is the **International Council on Systems Engineering**, a not-for-profit professional organization founded in 1990. Its members work on a shared question: how do we build complex systems that succeed as a whole, and not only part by part? ([About INCOSE](https://www.incose.org/about-incose))

One of its working groups publishes the **Guide to Writing Requirements**. Version 4 has 42 rules for writing requirements and 15 characteristics that good ones share. For example, a requirement should be necessary, unambiguous, singular and verifiable.

| INCOSE is | INCOSE is not |
|---|---|
| A professional community that publishes good practices | A government body or a regulator |
| A reference that a project can choose to follow | A law, or a certificate that your requirements are correct |

This guide uses those rules as its base and explains them in plain language, with examples from everyday software.

## When to use it

| Situation | Suggestion |
|---|---|
| Someone will pay for it, depend on it or maintain it | Use the guide, with the depth that each [criticality level](guide/criticality-levels.md) asks for |
| You are about to ask an AI agent to build it | Write the requirements first. The agent will fill each gap with a guess |
| The client's idea still fits in one paragraph | Start with the [product brief](templates/product-brief.md) |
| The project already exists and is confusing | Start with the [review checklist](templates/review-checklist.md) on the most critical feature |
| It is a throwaway prototype | A list of ideas may be enough |
| A failure could injure someone | Do not rely on this guide. You need a safety process and qualified people |

It is plain Markdown, so it works with any programming language, tool or process. People can read it as a guide, and AI agents can load it as a skill.

## The idea in one example

| | |
|---|---|
| **Weak** | The system should be fast. |
| **Ask** | Which operation? How many users at once? At what point does a delay become a problem? |
| **Better** | While [peak users] or fewer users are connected, the Inventory Service shall return at least [share] % of stock queries within [maximum wait] of receipt. |
| **Verify** | Load test with [peak users] simulated users. |

Fields in [square brackets] are values that **you** must supply, with a reason. This guide never invents them. See [Where values come from](guide/values.md).

Every pattern in this guide follows that path: a situation, the questions to ask, a sentence template, a weak and a better version, and a way to verify the result.

## How much is enough?

**Writing quality is constant. Depth scales with consequence.** Every requirement gets a clear, verifiable sentence. Fault cases, evidence and reviews grow with the [criticality level](guide/criticality-levels.md):

| Level | If it fails | Effort |
|---|---|---|
| **L1 Low** | Someone is annoyed | One good sentence |
| **L2 Medium** | A main task fails, but it can be corrected | Add rationale, main faults and a pass criterion |
| **L3 High** | Money, personal data, legal or irreversible harm | Cover every identified fault, and get the risk accepted |

## Plan both kinds before you code

Functional requirements let you start building. Non-functional requirements decide whether what you built survives real use. When nobody plans them, they appear in production, often as a broken business rule: the last item sold twice, or a customer charged twice. See [Plan them before you code](guide/non-functional.md#plan-them-before-you-code).

## Start here

| I want to... | Read |
|---|---|
| Learn what makes a requirement good, and why it pays off | [guide/fundamentals.md](guide/fundamentals.md) |
| Write or fix a requirement statement | [guide/writing-rules.md](guide/writing-rules.md) |
| Describe what the system does | [guide/functional.md](guide/functional.md) |
| Describe how well the system does it | [guide/non-functional.md](guide/non-functional.md) |
| Decide how complete a requirement must be | [guide/criticality-levels.md](guide/criticality-levels.md) |
| Justify every number | [guide/values.md](guide/values.md) |
| Prepare a stakeholder interview | [guide/elicitation.md](guide/elicitation.md) |
| Decide how to prove a requirement is met | [guide/verification.md](guide/verification.md) |
| Follow the process step by step | [examples/online-store.md](examples/online-store.md) |
| See an example that starts from an interview | [examples/barbershop-booking.md](examples/barbershop-booking.md) |

Templates to copy: [product brief](templates/product-brief.md), [requirement](templates/requirement.md), [specification](templates/specification.md), [review checklist](templates/review-checklist.md).

## Download and use it

On the repository page, select **Code**, then **Download ZIP**. Extract it and name the folder `requirements-guide`. There is nothing to install.

```
Idea  ->  Product brief  ->  Questions  ->  Requirements  ->  Your approval  ->  Implementation
```

### By yourself

1. Read [Fundamentals](guide/fundamentals.md).
2. Fill in the [product brief](templates/product-brief.md).
3. Follow the [online store walkthrough](examples/online-store.md) with your own project.

### With an AI agent

The package has two parts for agents:

| File | What it is |
|---|---|
| [SKILL.md](SKILL.md) | A skill. It teaches an agent to write, rewrite and review requirements. |
| [agents/requirements-analyst.md](agents/requirements-analyst.md) | An agent. It turns a brief into a full specification, asks about gaps and stops for your approval before any code. |

For Claude Code, copy them into your project like this:

```
your-project/
└── .claude/
    ├── skills/requirements-guide/        <- this whole folder
    └── agents/requirements-analyst.md    <- a copy of the agent file
```

For other tools, put the folder in your project and use the text of the agent file as the instructions of your agent.

Then ask, for example:

> Use the requirements-analyst agent to turn docs/product-brief.md into requirements.

> Review the requirements in docs/requirements.md and list what is ambiguous.

**The agent is experimental.** It has not been evaluated on a real project yet. Reports of what works and what fails are welcome.

An agent can write a clean sentence about the wrong thing. Read the result, answer the open questions and approve it yourself.

## What it is based on

- **INCOSE Guide to Writing Requirements, version 4** ([what is INCOSE?](#what-is-incose)), for the quality of requirement statements. This guide cites its rule numbers (R1 to R42) and characteristics (C1 to C15).
- **EARS**, the Easy Approach to Requirements Syntax, for sentence patterns.
- **ISO/IEC 25010:2023**, for the categories of non-functional requirements.

Explanations and examples here are original. This project is independent: it is not endorsed by, affiliated with or certified by INCOSE or ISO, and it does not replace their publications. See [NOTICE.md](NOTICE.md).

## Limits

- The people and businesses in the examples are fictional. Their values are left as named fields, because a made-up number would teach the wrong habit.
- Published reference values are cited with their scope. Check the source before you rely on one.
- Following this guide does not demonstrate compliance with any standard or regulation.
- This guide is not for systems that can injure people. Those need a safety process and qualified reviewers.
- The criticality levels are this project's own scheme, not part of INCOSE or ISO.

## Author and license

Maintained by [Felipe Bisotto](https://github.com/FelipeBisotto). Released under the [MIT License](LICENSE).
