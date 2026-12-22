# Writing rules

How to write one requirement well, and then a good set of them.

Fields in [square brackets] are values that you must supply, each with an [origin](values.md).

Rule numbers in parentheses refer to the Guide to Writing Requirements, version 4, published by INCOSE, the International Council on Systems Engineering ([what is INCOSE?](../README.md#what-is-incose)). The explanations are this project's own wording. Read the original for the authoritative text.

## Need, requirement, design

Keep these three apart.

| | Answers | Example |
|---|---|---|
| **Need** | What does someone want to achieve? | The warehouse manager needs to avoid running out of stock. |
| **Requirement** | What must the system do or be? | When the Stock Level of a product falls below the Reorder Point, the Inventory Service shall notify the Warehouse Manager within [notification time]. |
| **Design** | How will it be done? | A scheduled job checks a table and sends an email. |

If you find design in a requirement, ask "why?" until you reach the need (R31). Keep the design only when it is a real constraint, and record who imposed it.

## Anatomy of a statement

> **While** the vehicle is moving, **when** the driver presses the brake pedal, the Lighting Controller **shall** turn on the brake lights **within [response time]**.

| Part | In the example |
|---|---|
| State | While the vehicle is moving |
| Trigger | when the driver presses the brake pedal |
| Subject | the Lighting Controller |
| Obligation | shall |
| Response | turn on the brake lights |
| Measure | within [response time] |

State and trigger are optional. The subject, `shall` and the response are not. Most functional responses also need a measure.

## Sentence patterns (EARS)

| Pattern | Use it for | Template |
|---|---|---|
| Ubiquitous | Something always true | The `<system>` shall `<response>`. |
| State-driven | Behavior during a state | While `<state>`, the `<system>` shall `<response>`. |
| Event-driven | Reaction to a trigger | When `<trigger>`, the `<system>` shall `<response>`. |
| Optional feature | Only some configurations | Where `<feature is included>`, the `<system>` shall `<response>`. |
| Unwanted behavior | Faults, errors and misuse | If `<unwanted condition>`, then the `<system>` shall `<response>`. |
| Complex | A combination | While `<state>`, when `<trigger>`, the `<system>` shall `<response>`. |

Choosing `When` or `While` matters. `When` fires once, at the moment something happens. `While` holds for as long as the state lasts. If a condition could already be true before the system starts looking, a `When` statement can miss it.

## The rules to learn first

### 1. Name who does it (R2, R3)

- Weak: The report shall be generated daily.
- Better: The Reporting Service shall generate the Daily Sales Report by [report time] UTC each day.

Passive voice hides the responsible part. The subject must also match the level of the document: in a system specification, the subject is the system, not one of its internal modules.

### 2. Replace vague words with measures (R7, R34)

- Weak: The device shall start quickly.
- Better: When power is applied, the Device shall display the Home Screen within [start-up time].

Watch for *fast, easy, robust, adequate, user-friendly, sufficient, modern, efficient, several* and *minimize*. Each one is a question you have not asked yet. Do not replace a vague word with an invented number: [find its origin](values.md), or leave the field open.

### 3. Remove escape routes (R8, R9)

- Weak: The system shall, where possible, support common formats such as PDF, etc.
- Better: The Export Service shall export the Inspection Report in PDF format.

*Where possible* and *as appropriate* make a requirement optional. *Etc.* and *including but not limited to* make it endless. List what is needed (R22).

### 4. One thought per statement (R18, R19)

- Weak: The system shall validate the order and send a confirmation and update stock.
- Better: Three requirements, one for each action.

Try this test: could one half pass and the other half fail? If so, split it. Two nouns that are always verified together can stay in one statement.

### 5. Say it directly (R10, R20)

- Weak: The system shall be able to provide the capability to print labels in order to help operators.
- Better: When the Operator selects Print, the Labeling Station shall print the Shipping Label within [printing time].

Move the reason to the rationale field. It is useful, but it is not part of the obligation.

### 6. Say what it does, not what it does not (R16)

- Weak: The system shall not accept invalid dates.
- Better: If the Operator enters a date outside the Valid Date Range, then the Booking Service shall reject the entry with error message E-12.

A negative is hard to verify, because no test covers every way of not doing something. Some prohibitions are legitimate, especially in security and safety. Bound those by listing the cases.

### 7. Be careful with absolutes (R26, R32)

- Weak: The service shall always be available to all users.
- Better: The Order Service shall be Available for at least [availability] % of each calendar month.

Before writing *always, never* or *100 %*, ask if you could prove it. When you mean every member of a group, prefer *each* to *all* or *any*.

### 8. Make conditions explicit (R27, R28)

- Weak: The pump shall stop on high pressure and high temperature.
- Better: When Tank Pressure exceeds [pressure limit] or Tank Temperature exceeds [temperature limit], the Pump Controller shall stop the Pump within [stop time].

The weak version can mean that both conditions are needed or that either is enough. Those are different systems.

### 9. Define terms, units and ranges (R4, R6, R33, R36)

- Weak: The room shall be kept at a comfortable temperature.
- Better: While the Room is Occupied, the Climate Controller shall maintain the Room Temperature between [minimum] °C and [maximum] °C.

Put *Occupied* and *Room Temperature* in the glossary, then use the same term every time. Using synonyms for variety, as in good prose, creates ambiguity here.

### 10. Make each statement stand alone (R24, R25)

- Weak: It shall also send this to the user.
- Better: When a Payment is approved, the Payment Service shall send the Payment Receipt to the Customer within [sending time].

Requirements get filtered, exported and moved. A pronoun or a heading that explained the statement may not travel with it.

### 11. State time precisely (R35)

- Weak: The alarm shall eventually be cleared after the fault.
- Better: When the Fault Condition ends, the Alarm Panel shall clear the Fault Alarm within [clearing time].

Avoid *eventually, immediately, before* and *after* without a reference event and a limit.

## All 42 rules at a glance

| Rule | Topic | In short |
|---|---|---|
| R1 | Structured statements | Use an agreed sentence pattern. |
| R2 | Active voice | Put the responsible entity first. |
| R3 | Appropriate subject-verb | Match both to the level of the document. |
| R4 | Defined terms | Put special terms in a glossary. |
| R5 | Definite articles | Prefer *the* to *a* for a specific thing. |
| R6 | Common units of measure | Give every quantity a unit. |
| R7 | Vague terms | Replace them with a measure. |
| R8 | Escape clauses | Remove *where possible* and similar phrases. |
| R9 | Open-ended clauses | Remove *etc.* and similar phrases. |
| R10 | Superfluous infinitives | Drop *be able to* and *be capable of*. |
| R11 | Separate clauses | Give each condition its own clause. |
| R12 | Correct grammar | Grammar errors change meaning. |
| R13 | Correct spelling | Check that similar words are not swapped. |
| R14 | Correct punctuation | A comma can change the scope of a condition. |
| R15 | Logical expressions | Agree on how to write AND, OR and grouping. |
| R16 | Use of "not" | Prefer the positive behavior. |
| R17 | Oblique symbol | Avoid */* and *and/or*, except in units. |
| R18 | Single-thought sentence | One obligation per statement. |
| R19 | Combinators | *And*, *or*, *unless* and *but* often hide a second requirement. |
| R20 | Purpose phrases | Move *in order to* into the rationale. |
| R21 | Parentheses | Text in them has unclear force. |
| R22 | Enumeration | List items instead of naming a loose group. |
| R23 | Supporting diagram, model, or ICD | Refer to one when words become too complex. |
| R24 | Pronouns | Repeat the noun. |
| R25 | Headings | Do not rely on them for meaning. |
| R26 | Absolutes | Avoid targets that cannot be proven. |
| R27 | Explicit conditions | State when the requirement applies. |
| R28 | Multiple conditions | Say if all are needed or any is enough. |
| R29 | Classification | Tag the type so gaps are visible. |
| R30 | Unique expression | State each requirement once. |
| R31 | Solution free | Say what, not how. |
| R32 | Universal qualification | Prefer *each* to *all*, *any* or *both*. |
| R33 | Range of values | Give limits or tolerances. |
| R34 | Measurable performance | Give a target that can be measured. |
| R35 | Temporal dependencies | Tie time words to an event and a limit. |
| R36 | Consistent terms and units | One name and one unit for each thing. |
| R37 | Acronyms | Define them and use them consistently. |
| R38 | Abbreviations | Avoid them. |
| R39 | Style guide | Agree on one for the project. |
| R40 | Decimal format | Use one number format and a justified precision. |
| R41 | Related needs and requirements | Keep related ones together. |
| R42 | Structured sets | Organize the set with a standard outline. |

## Is the statement good?

These are the characteristics that the rules aim for, as quick questions in this project's own wording. [Fundamentals](fundamentals.md) explains each one with an example.

| Each statement | Ask |
|---|---|
| C1 Necessary | What is lost if it is deleted? |
| C2 Appropriate | Is this the right level of detail for this document? |
| C3 Unambiguous | Would two readers build the same thing? |
| C4 Complete | Can it be understood without asking anyone? |
| C5 Singular | Is there only one obligation? |
| C6 Feasible | Can it be done within cost, time and technology limits? |
| C7 Verifiable | Can you describe how it would pass or fail? |
| C8 Correct | Does it reflect the need it came from? |
| C9 Conforming | Does it follow the project's pattern and style? |

| The whole set | Ask |
|---|---|
| C10 Complete | Is every need covered? |
| C11 Consistent | Do any requirements, terms or units conflict? |
| C12 Feasible | Can they all be met together? |
| C13 Comprehensible | Does the set make clear what is expected? |
| C14 Able to be validated | Can you show that meeting the set meets the needs? |
| C15 Correct | Does the set represent what stakeholders need? |

## When to bend a rule

These rules serve clarity. If following one makes a statement harder to understand, break it deliberately and record why. A specification that passes every rule can still describe the wrong system, which is why [elicitation](elicitation.md) matters.
