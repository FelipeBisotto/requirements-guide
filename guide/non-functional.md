# Non-functional patterns

Non-functional requirements describe how well the system performs its functions, and under which constraints. Many projects call them *quality requirements*.

The usual mistake is to name a quality and stop: "the system shall be secure". A useful one has four parts:

1. **Scope:** which function or part it applies to.
2. **Condition:** under which load, environment or state.
3. **Measure:** what is measured, and how.
4. **Target:** the value that separates pass from fail.

Fields in [square brackets] are values that you must supply, each with an [origin](values.md). Capitalized terms would be defined in the project glossary.

## Plan them before you code

Functional requirements let you start building. They say what the system does, so they turn naturally into screens, endpoints and tasks. That is why they get all the attention.

Non-functional requirements stay quiet. On a developer's machine there is one user, little data, a fast network and nobody attacking. Everything works. The missing requirement shows up when the system goes to production, or later, when a customer finds it.

> **Functional requirements let you start. Non-functional requirements decide whether what you built survives real use.**

### They break business rules too

A missing non-functional requirement does not only make a system slow. It can make a correct rule give a wrong result.

| Business rule, correct in development | What nobody planned | What happens in production |
|---|---|---|
| An order cannot exceed the stock. | Many customers buying at once | Two orders take the last unit. |
| Each order is charged once. | A slow payment provider and automatic retries | The customer is charged twice. |
| The coupon is valid until midnight. | Users and servers in different time zones | The coupon ends hours early for some customers. |
| Only managers can see salaries. | Access checked on the screen only | Anyone who calls the API directly can read them. |
| The monthly report includes every sale. | Growth in the volume of data | The report times out, or someone exports only part of it. |

In each case, a functional test with one user passes. The rule was right, and the conditions around it were never specified.

### Why late is expensive

Some qualities can be improved later without much pain. Others shape the structure of the system, and adding them afterwards means rebuilding it.

| Decide | Topics | Why then |
|---|---|---|
| **Before choosing the architecture** | Peak load, data volume, availability, recovery, sensitive data, legal limits, offline use | They influence the database, the hosting, the integrations and the cost. |
| **Before implementing each feature** | Response time, simultaneous use, repeated requests, permissions, what to record | They change how that feature is written and tested. |
| **Before going to production** | Confirm targets under realistic load, monitoring, alerts, tested recovery | This is the time to *verify* the decisions, not to make them. |

Planning early does not mean building for a huge audience. "Only our own team will use it, at most [team size] people at once" is an excellent non-functional input. It prevents surprises, and it also prevents over-engineering.

### Ten questions before the first line of code

1. How many people will use it at the same time, on the busiest day?
2. How much data will exist in **X** years?
3. How long can someone wait for the most important operation?
4. What if two people do the same thing at the same moment?
5. What if the same request arrives twice?
6. What if an external service is slow or offline?
7. How long can the system be down, and how much data can be lost?
8. Which data is sensitive, and who may see or change it?
9. Where are the users, and with which devices, languages and time zones?
10. How will we know that something is wrong before a customer tells us?

**Choosing X.** There is no universal number. Use the period for which today's decisions must hold, and write down the reason: the end of a contract, the next planned rewrite, a legal retention period or the expected life of the product. "X is the number of years that the law requires us to keep invoices" is an answer. "It sounds reasonable" is not.

The same applies to every value in a requirement. If nobody can say where a number came from, it is still an open question. See [Where values come from](values.md).

"We do not know yet" is an acceptable answer if it is written down, with a person and a date. Use the [criticality levels](criticality-levels.md) to decide which answers cannot wait.

### Pair each feature with its conditions

Do not leave non-functional requirements for a separate document that nobody opens. Write them beside the function they protect:

> **Functional:** When the Customer confirms an Order, the Store shall reserve the ordered quantity of each product.
>
> **Non-functional:** While [peak customers] or fewer Customers are confirming Orders at the same time, the Store shall complete at least [share] % of reservations within [maximum wait].
>
> **Rule that must hold under that load:** The Store shall keep the reserved quantity of each product less than or equal to its Stock Level.

The third statement is functional in form. The load in the second one is what makes it hard to meet, so test them together.

## Coverage check

ISO/IEC 25010:2023 names nine product quality characteristics. Use them as a reminder of what to ask about. Not every system needs a requirement in each one, but a missing one should be a decision and not an accident.

| Characteristic | Starting question | Pattern |
|---|---|---|
| Functional suitability | Are the right functions present, with correct results? | [Functional patterns](functional.md) |
| Performance efficiency | How fast, how much, with which resources? | NF-1, NF-2 |
| Compatibility | What must it work with or run beside? | F-5 |
| Interaction capability | Who uses it, and what must they manage to do? | NF-5 |
| Reliability | How often may it fail, and how fast must it recover? | NF-3, NF-6 |
| Security | What must be protected, and from whom? | NF-4 |
| Maintainability | What will change, and how quickly must it change? | - |
| Flexibility | Where else must it run, and how far must it scale? | - |
| Safety | Who could be harmed, and how? | See note |

**Safety note:** safety requirements come from a hazard analysis, not from a writing pattern. Use this guide to word them clearly, and a proper safety process to find them.

Projects with hardware also need environmental and physical requirements, such as temperature, vibration, mass and power.

## NF-1 Response time

**Ask**
- Which operation matters most?
- At what delay does the user give up or the process fail?
- How many users or requests at the same time?
- Is an occasional slow response acceptable? How many?

**Template:** While `<load condition>`, the `<system>` shall `<complete the operation>` within `<time>` for at least `<percentage>` of `<requests>`.

- **Weak:** Searches shall be fast.
- **Better:** While [peak users] or fewer users are connected, the Inventory Service shall return at least [share] % of stock queries within [maximum wait] of receipt.

**Origin of the values:** take the peak from access logs or a forecast with a stated basis. For the wait, start from the [published limits](values.md#published-reference-values) and confirm it with users. The share is a decision about how many slow responses are acceptable.

**Why it is better:** it fixes the load, the points between which time is measured, and the share that must comply. An average would hide the slowest responses.

**Verify:** test. Apply the maximum load for an agreed period and calculate the percentage.

## NF-2 Capacity

**Ask**
- How many today? How many in the lifetime of the system?
- When is the peak, and how long does it last?
- What should happen beyond the limit?

**Template:** The `<system>` shall `<handle>` at least `<quantity>` of `<item>` `<per period or at the same time>`.

- **Weak:** The system shall support many devices.
- **Better:** The Telemetry Gateway shall process at least [peak rate] Telemetry Messages per second for [peak duration].

**Origin of the values:** calculate the rate from the number of devices times the messages that each one sends per second. Measure the duration of a real peak.

**Why it is better:** a peak and a sustained load are different problems. The duration tells them apart.

**Verify:** test. Send the stated rate for the stated duration, then compare the messages sent with the messages processed.

**Companion requirement:** the behavior above the limit, written with F-3.

## NF-3 Availability

**Ask**
- When do people really need it? All day, or only in working hours?
- What does each hour of downtime cost?
- Does planned maintenance count?
- What exactly counts as "down"?

**Template:** The `<system>` shall be `<Available, as defined>` for at least `<percentage>` of `<period>`.

- **Weak:** The system shall be available 24/7.
- **Better:** The Order Service shall be Available for at least [availability] % of each calendar month.

**Origin of the value:** [calculate it](values.md#useful-calculations) from the number of hours offline that the stakeholder accepts.

Glossary entry: **Available** means that the Order Service accepts a valid Order within [maximum wait]. Planned maintenance announced at least [notice period] in advance is excluded from the calculation.

**Why it is better:** the target comes from a number of hours that a stakeholder can accept or reject. *24/7* gives no such choice.

**Verify:** analysis of the architecture before release, then monitoring in operation. A short test cannot prove a monthly percentage.

## NF-4 Protection of data

**Ask**
- Which data would cause harm if exposed, changed or lost?
- Who may see it, and who may change it?
- Which law, contract or policy applies?
- How would you find out about a breach?

**Template:** If `<unauthorized condition>`, then the `<system>` shall `<protective response>`.

- **Weak:** Patient data shall be secure.
- **Better:** If a User without the Clinician role requests a Patient Record, then the Records Service shall deny the request with status Forbidden.

**Why it is better:** it covers one threat in a way that can be tested. *Secure* is a goal, and it takes a set of requirements to reach it.

**Verify:** test. Request a record with each role that is not Clinician.

**Companion requirements:** protection in transit and in storage, record of access attempts (F-6), and session expiry. Derive them from a threat analysis.

## NF-5 Ease of use

**Ask**
- Who is the user, and what do they already know?
- Which task must they complete, and in what environment?
- What training will they have?
- Which mistake would be the most expensive?

**Template:** The `<system>` shall enable at least `<proportion>` of `<user group>` to complete `<task>` within `<time>` `<under stated conditions>`.

- **Weak:** The interface shall be intuitive.
- **Better:** The Check-in Kiosk shall enable at least [success share] % of first-time Passengers to complete Check-in within [task time] without staff assistance.

**Origin of the values:** measure how long the task takes today, and how often people need help. Improve on that baseline by an amount that the stakeholder accepts.

**Why it is better:** *intuitive* is an opinion. Completing a task is an observation.

**Verify:** test with representative users. Agree on the number and profile of participants beforehand, because a small group gives only an indication.

## NF-6 Recovery

**Ask**
- After a failure, how long can people wait?
- How much recent data can be lost?
- Who starts the recovery, a person or the system?
- Has recovery ever been tried?

**Template:** If `<failure>`, then the `<system>` shall `<restore the service or data>` within `<time>`.

- **Weak:** The system shall recover from failures.
- **Better:** If the Primary Database becomes unavailable, then the Order Service shall resume accepting Orders within [recovery time].

**Origin of the value:** ask how long the business can work without the service before the loss is unacceptable.

**Why it is better:** it names the failure, the service that must return and the limit.

**Verify:** test. Stop the Primary Database under normal load and measure the time until an Order is accepted.

**Companion requirement:** the maximum age of the data that may be lost. Recovery time and data loss are separate decisions.
