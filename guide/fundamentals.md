# Fundamentals

What makes a requirement good, why critical industries insist on it, and why your everyday project should care.

New to requirements? Start here. Each concept answers the same four questions:

- **What it is**
- **Why critical systems demand it**
- **Why everyday software needs it**
- **What you gain**

One example runs through the page: a small online store.

Codes such as C5 refer to the characteristics in the Guide to Writing Requirements, version 4, published by INCOSE, the International Council on Systems Engineering ([what is INCOSE?](../README.md#what-is-incose)). The explanations are this project's own wording.

## Why bother?

A requirement is an agreement about what the system must do or be. Everyone who designs, codes, tests or pays for the system relies on it. When it is wrong, they can all do good work and still deliver the wrong thing.

**Two critical systems**

- **Mars Climate Orbiter, 1999.** One piece of ground software produced thruster data in English units, while the software that used the data expected metric units. The spacecraft was lost. The investigation also found weaknesses in process and communication. ([NASA report](https://llis.nasa.gov/llis_lib/pdf/1009464main1_0641-mr.pdf))
- **Ariane 5, flight 501, 1996.** Software reused from Ariane 4 relied on assumptions about the flight path that were no longer true for Ariane 5. The launcher was destroyed about 40 seconds into its flight sequence. The inquiry concluded that the loss of guidance information was due to specification and design errors in the software. ([ESA summary](https://www.esa.int/Newsroom/Press_Releases/Ariane_501_-_Presentation_of_Inquiry_Board_report))

**Ordinary software has the same problem, with quieter consequences**

In a survey of 228 companies in 10 countries, 48 % named incomplete or hidden requirements among their main requirements problems. It was the most cited problem, followed by communication flaws between the team and the customer, with 41 %. ([Survey analysis](https://arxiv.org/pdf/1707.00144))

Nobody writes an inquiry report when a store charges the wrong shipping cost. The team just pays for it in rework, support calls and lost customers.

## Part 1: Keeping track

These three things are not part of the sentence. They travel with it.

### Unique identifier

**What it is.** A code such as `REQ-014` that belongs to one requirement forever.

**Critical systems.** Many people discuss, change and test a large number of requirements. Without an identifier, nobody can prove which one was tested.

**Everyday software.** "The checkout rule, the new one, not the one from March" is how misunderstandings begin.

**What you gain.** One short code works in a conversation, a commit, a test and a bug report.

| Weak | Better |
|---|---|
| "The rule about shipping" | `REQ-014 Free shipping threshold` |

Never reuse the ID of a deleted requirement. Avoid codes that carry meaning, such as a chapter number, because the meaning changes and the code must not.

### Traceability

**What it is.** Links that let you walk in both directions: from a need to its requirements, code and tests, and back again.

**Critical systems.** Reviewers need evidence that every requirement was implemented and verified, and that nothing was added without a reason. NASA, for example, [requires bidirectional traceability](https://swehb.nasa.gov/x/TYCZD) for its software, to a degree that depends on the software's class.

**Everyday software.** Someone asks, "What breaks if we change this?" Without links, the answer is a guess.

**What you gain.** You see the impact of a change before making it, find needs that nobody built, and find features that nobody asked for.

```
N-2 Need         The owner needs customers to buy more per order.
 └─ REQ-014      Free shipping threshold
     ├─ Code     shipping module, comment "REQ-014"
     └─ Test     "REQ-014 applies free shipping at the threshold"
```

In a small project, writing the ID in the commit and in the test name is enough to start.

### Source and rationale

**What it is.** The source says who or what asked for it. The rationale says why it exists and where its values came from.

**Critical systems.** Ariane 5 shows the danger of reusing a decision without re-examining the assumptions behind it. A written rationale makes the assumption visible to the next team.

**Everyday software.** Later, nobody remembers why a limit has its value, so nobody dares to change it.

**What you gain.** You can change or delete a requirement with confidence, because you know what it was protecting.

> **REQ-014 rationale:** the owner set [free shipping threshold] just above the average order value, measured from last year's sales, to encourage one more item. Review it if the average changes.

The reason matters more than the number. See [Where values come from](values.md).

## Part 2: A good statement

### Necessary (C1)

**What it is.** If you delete it, a real need is left unmet.

**Critical systems.** Each unnecessary function must still be built, verified and maintained, and it is one more thing that can fail.

**Everyday software.** Features added "just in case" cost time now and maintenance forever.

**What you gain.** A smaller product that is cheaper to change.

| Weak | Better |
|---|---|
| The Store shall export reports in every common format. *(Nobody asked.)* | Delete it, or keep the one format that the accountant uses. |

### Appropriate (C2)

**What it is.** The level of detail fits the document. It says what is needed and leaves the how to the design.

**Critical systems.** Each level of the system has its own owner. A system requirement that dictates a component detail takes a decision away from the people qualified to make it.

**Everyday software.** "Add a dropdown" may be the client's guess at a solution, not the need.

**What you gain.** Developers stay free to find a simpler or cheaper solution.

| Weak | Better |
|---|---|
| The Store shall store carts in a Redis cache. | When the Customer returns within [cart retention period], the Store shall display the Saved Cart. |

### Unambiguous (C3)

**What it is.** Different readers reach the same understanding.

**Critical systems.** Two teams with two readings build two parts that do not fit. The units in the Mars Climate Orbiter were a mismatch of this kind.

**Everyday software.** The developer, the tester and the client each imagine a different "recent orders" list, and find out in the demo.

**What you gain.** Fewer questions during development and fewer surprises at delivery.

| Weak | Better |
|---|---|
| The Store shall show recent orders. | The Order History Page shall display each Order created in the last [history period]. |

### Complete (C4)

**What it is.** The statement carries what the reader needs: the condition, the action, the limit and the unit.

**Critical systems.** Missing information is filled with an assumption, and nobody reviews an assumption that was never written.

**Everyday software.** The missing half usually appears as a bug: "What should happen if the card is declined?"

**What you gain.** Decisions are made while they are still cheap to change.

| Weak | Better |
|---|---|
| The Store shall send a confirmation. | When an Order is paid, the Store shall send the Order Confirmation to the Customer's email address within [notification time]. |

### Singular (C5)

**What it is.** One statement holds one requirement. A statement that covers several must be split.

**Critical systems.** If a statement contains three obligations and one fails, the result is neither pass nor fail. The evidence becomes useless.

**Everyday software.** A task that stays "almost done" may be several requirements under one name.

**What you gain.** Each requirement can be estimated, built, tested and postponed by itself.

| Weak | Better |
|---|---|
| The Store shall validate the coupon, apply the discount and email the receipt. | Three requirements, with three IDs. |

### Feasible (C6)

**What it is.** It can be achieved within the limits of cost, time, technology and law.

**Critical systems.** An impossible requirement found late can stop a whole program.

**Everyday software.** "100 % uptime" is easy to promise and impossible to deliver.

**What you gain.** An honest conversation about cost before the contract, not after it.

| Weak | Better |
|---|---|
| The Store shall never be offline. | The Store shall be Available for at least [availability] % of each calendar month. |

### Verifiable (C7)

**What it is.** You can describe an inspection, analysis, demonstration or test that ends in pass or fail.

**Critical systems.** Nobody accepts "we believe it works". Approval depends on evidence.

**Everyday software.** Without a clear pass, "done" is a matter of opinion, and the strongest opinion is the client's.

**What you gain.** An objective definition of done. The test is almost written for you.

| Weak | Better |
|---|---|
| The checkout shall be easy. | The Checkout shall enable at least [success share] % of first-time Customers to complete a purchase within [task time] without assistance. |

### Correct (C8)

**What it is.** It says what the stakeholder actually needs. A statement can be clear, complete, testable and still wrong.

**Critical systems.** A product built perfectly to a wrong requirement is still wrong. That is why validation is a separate activity from verification.

**Everyday software.** The client reads it, nods, and says in the demo, "That is not what I meant."

**What you gain.** You build the right thing the first time. Only the stakeholder can confirm this one, so send it back and ask.

| Weak | Better |
|---|---|
| Free shipping for orders **above** the threshold. *(The owner meant "from the threshold".)* | When the Order Subtotal is equal to or greater than [free shipping threshold], the Store shall set the Shipping Cost to zero. |

### Conforming (C9)

**What it is.** It follows the pattern and style that the project agreed on.

**Critical systems.** With many statements, a uniform shape makes the odd one stand out.

**Everyday software.** People writing in different styles make every document slow to read.

**What you gain.** Faster reading and reviews. People and AI agents can both process a consistent format more reliably.

| Weak | Better |
|---|---|
| "email when shipped!!" | When an Order is shipped, the Store shall send the Shipping Notification to the Customer within [notification time]. |

## Part 3: A good set

Good sentences can still form a bad specification. Look at the set as a whole.

### Complete set (C10)

**What it is.** Every need is covered, including faults, limits and non-functional qualities.

**Critical systems.** The dangerous requirement is often the one that is missing.

**Everyday software.** It is easy to specify the purchase and forget the refund.

**What you gain.** Fewer "we forgot about that" moments after launch.

### Consistent and cohesive set (C11)

**What it is.** The requirements do not conflict or repeat each other. They use the same terms and units, and they work together as one product.

**Critical systems.** Two parts can each meet their own requirement and still fail together.

**Everyday software.** Two pages give different deadlines to return a product. The customer will choose the longer one.

**What you gain.** One version of the truth, and changes made in one place.

| Conflict | Resolution |
|---|---|
| REQ-020 uses *client*, REQ-021 uses *customer*, REQ-022 uses *user*. | Define **Customer** in the glossary and use it in all three. |

### Feasible set (C12)

**What it is.** The requirements can all be met together, not only one by one.

**Critical systems.** Lighter, stronger and cheaper may each be possible, but not at the same time.

**Everyday software.** Each feature fits the deadline. All of them together do not.

**What you gain.** Trade-offs become decisions, not accidents.

### Comprehensible set (C13)

**What it is.** A new reader can understand what is expected of the system and how it fits its surroundings.

**Critical systems.** Systems outlive the teams that build them.

**Everyday software.** So do small ones, when the only developer leaves.

**What you gain.** Faster onboarding and easier handover.

### Able to be validated (C14)

**What it is.** You can show that a system meeting this set would satisfy the needs behind it.

**Critical systems.** The question "will this work in real operation?" must be answered before real operation.

**Everyday software.** A prototype or a walk through the set with a real user can answer it early.

**What you gain.** Early proof that the plan leads to something useful.

### Correct set (C15)

**What it is.** The set, taken together, faithfully represents what the stakeholders need.

**Critical systems.** Needs change during a long project, so the set has to be checked again.

**Everyday software.** Needs change here too, often after the first demo.

**What you gain.** A specification that stays true, not a document that was true once.

## Is it worth it?

It has a cost. Writing carefully takes longer than writing quickly, and the return depends on the project. A weekend prototype may need only a list of ideas.

For anything that someone will pay for, depend on or maintain, the useful question is not *whether* to decide what happens when a payment fails. Someone will decide it. The question is whether that happens in a conversation now, or in production later.

You also do not need the full weight of a critical project. Keep the sentence quality, and choose the depth with the [criticality levels](criticality-levels.md).

## Where to begin tomorrow

1. Give each requirement an ID.
2. Write one obligation per statement.
3. Add an observable result, or a number with a unit and an origin.
4. Write down why.
5. Put the ID in the test.

**Next:** the [writing rules](writing-rules.md) show how to reach these characteristics, sentence by sentence.
