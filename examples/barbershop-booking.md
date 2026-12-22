# Example: barbershop booking

An ordinary system, specified with care from the first conversation to the verification plan.

The shop and the people are fictional. Values that only the owner could give stay as [named fields], because a made-up number would teach the wrong habit. The [value register](#5-value-register) shows the origin of each one. Nobody's life depends on this system. Even so, a badly written requirement here can double-book a customer or charge someone for a haircut they never get.

## 1. The conversation

The shop has several barbers. The owner wants online booking.

> **Owner:** Sometimes two customers arrive at the same time for the same barber. It is embarrassing.
>
> **Analyst:** Tell me about the last time.
>
> **Owner:** Saturday. One booked by phone and the other by message, and I wrote only one down. Saturdays are the worst, because people also book and do not come. I want to charge a deposit on Saturdays.
>
> **Analyst:** What if the payment takes a while to be confirmed? Do you hold the time for them?
>
> **Owner:** For a bit. Say, [hold time]. That is how long I can wait before I lose the next customer. After that, someone else can have it.
>
> **Analyst:** And if the payment is confirmed after that?
>
> **Owner:** I had not thought about that. Then I give the money back. I do not want to argue with a customer over money.
>
> **Analyst:** What about the other days?
>
> **Owner:** No deposit. Just remind them the day before. People forget.
>
> **Analyst:** Who will use it, and how?
>
> **Owner:** Everyone, on the phone. It has to be simple.
>
> **Analyst:** How long would a customer try before calling you instead?
>
> **Owner:** [patience limit]. After that they call, and I have to stop a haircut to answer.

The question about the late payment gave us the most serious requirement in the set. The owner would not have raised it alone.

## 2. Needs

| ID | Need |
|---|---|
| N-1 | The owner needs each barber to have one customer at a time, so that nobody arrives to find the time taken. |
| N-2 | The owner needs customers to commit to Saturday bookings, so that fewer times go unused. |
| N-3 | The owner needs customers to be charged fairly, so that there are no disputes over money. |
| N-4 | The owner needs customers to remember their bookings, so that fewer times go unused. |
| N-5 | The customer needs to book from a phone without help, so that they do not have to call. |

## 3. Glossary

| Term | Definition |
|---|---|
| **Slot** | A period of one barber, with the length [slot length]. |
| **Free** | A Slot with no Booking and no Payment Pending request. |
| **Regular Slot** | A Slot from Monday to Friday. |
| **Saturday Slot** | A Slot on a Saturday. The shop is closed on Sundays. |
| **Booking Request** | A customer's request for one Slot. |
| **Booking** | A Booking Request that the Booking Service has accepted. |
| **Deposit** | The amount set by the owner for a Saturday Slot. |
| **Payment Pending** | The state of a Booking Request for a Saturday Slot from its confirmation by the Customer until the charge is approved or declined, or the request becomes Expired. |
| **Expired** | The state of a Booking Request that got no payment result in time. |

## 4. Requirements

### Booking

| ID | Level | Statement | Need |
|---|---|---|---|
| REQ-001 | L2 | When the Customer confirms a Booking Request for a Free Regular Slot, the Booking Service shall create the Booking within 10 s. | N-1, N-5 |
| REQ-002 | L2 | The Booking Service shall hold at most one Booking for each Slot. | N-1 |
| REQ-003 | L2 | If the Customer confirms a Booking Request for a Slot that is no longer Free, then the Booking Service shall reject the Booking Request with message Slot Taken within 10 s. | N-1 |

### Deposit

| ID | Level | Statement | Need |
|---|---|---|---|
| REQ-004 | L3 | When the Customer confirms a Booking Request for a Free Saturday Slot, the Booking Service shall request one charge of the Deposit from the Payment Provider within 10 s. | N-2, N-3 |
| REQ-005 | L3 | When the Payment Provider approves the charge for a Payment Pending request, the Booking Service shall create the Booking within 10 s. | N-2 |
| REQ-006 | L3 | If the Payment Provider declines the charge for a Payment Pending request, then the Booking Service shall set the Slot to Free within [release time]. | N-2 |
| REQ-007 | L3 | If a Booking Request remains Payment Pending for [hold time], then the Booking Service shall set the Booking Request to Expired within [release time]. | N-2 |
| REQ-008 | L3 | If the Payment Provider approves the charge for an Expired request, then the Booking Service shall request a full refund from the Payment Provider within [refund request time]. | N-3 |
| REQ-009 | L3 | When the Booking Service requests a charge or a refund, the Booking Service shall record the request type, the Booking Request identifier, the amount and the UTC time in the Payment Log. | N-3 |

### Reminder and convenience

| ID | Level | Statement | Need |
|---|---|---|---|
| REQ-010 | L2 | When the start of a Booking is 24 h away, the Booking Service shall send the Reminder to the Customer within [reminder tolerance]. | N-4 |
| REQ-011 | L1 | When a Booking is created, the Booking Page shall display the Add to Calendar link. | N-4 |

### Ease of use

| ID | Level | Statement | Need |
|---|---|---|---|
| REQ-012 | L2 | The Booking Page shall enable at least [success share] % of first-time Customers to complete a Booking on a phone within [patience limit] without assistance. | N-5 |

## 5. Value register

Every number and every field in the requirements has a line here.

| Value | Origin | Basis, or how to get it | Status |
|---|---|---|---|
| 10 s | Published research | Outer limit for keeping a user's attention, [Nielsen Norman Group](https://www.nngroup.com/articles/website-response-times/). Used where a customer is waiting for an answer. | Owner to confirm |
| 24 h | Stakeholder decision | The owner said "the day before". | Owner to confirm the exact hour |
| At most one Booking | Stakeholder decision | A barber serves one customer at a time. | Confirmed in the conversation |
| `[slot length]` | Measurement | Time a sample of real haircuts, including the slow ones. | Open |
| `[hold time]` | Stakeholder decision | The owner's limit before losing the next customer. | Open |
| `[release time]` | Stakeholder decision | How long a Slot may look taken when it is not. | Open |
| `[refund request time]` | Stakeholder decision | How long the customer's money may be held without a booking. Check the law and the Payment Provider's contract. | Open |
| `[reminder tolerance]` | Stakeholder decision | How late a reminder can arrive and still be useful. | Open |
| `[patience limit]` | Stakeholder decision | When customers give up and call. Confirm by observing some of them. | Open |
| `[success share]` | Measurement and decision | Measure how many need help today, then agree on the improvement. | Open |

## 6. One requirement in full

Every L3 requirement would have a record like this one.

### REQ-008 Refund a late payment

**Statement:** If the Payment Provider approves the charge for an Expired request, then the Booking Service shall request a full refund from the Payment Provider within [refund request time].

- **Type:** Functional, unwanted behavior
- **Level:** L3
- **Source:** N-3, conversation with the owner
- **Rationale:** after [hold time] the Slot may belong to someone else, so the customer has paid for nothing. The owner chose to refund. The owner still has to set the time limit.
- **Worst consequence:** the customer pays and gets no booking.
- **Verification method:** Test
- **Pass criterion:** with a simulated Payment Provider, an approval that arrives after [hold time] leads to one full refund request within [refund request time], and no Booking is created.
- **Related unhappy paths:** REQ-006, REQ-007
- **Reviewed by:** pending
- **Accepted by:** pending

## 7. What the review found

The first draft was different. These are the problems that the [checklist](../templates/review-checklist.md) exposed.

| First draft | Problem | Result |
|---|---|---|
| The system should prevent double bookings. | Not an obligation, and no observable result | REQ-002 and REQ-003 |
| The customer pays a deposit and the slot is reserved. | Two thoughts, passive voice, and nothing about failure (R2, R18) | REQ-004 to REQ-008 |
| A late payment is refunded immediately. | No responsible system, and *immediately* has no limit (R2, R35) | REQ-008 |
| The page shall be simple. | Vague (R7) | REQ-012 |
| Reminders are sent the day before. | A booking made with less than 24 h to go never reaches the trigger | Decision needed, see OI-2 |

## 8. Verification plan

Nothing has been built, so the status of every item is *Planned*.

| Requirement | Method | Pass criterion |
|---|---|---|
| REQ-001 | Test | The Booking exists within 10 s of confirmation. |
| REQ-002 | Test | Two simultaneous requests for one Slot result in one Booking. Two is the smallest number that can conflict. Repeat for a Regular Slot and a Saturday Slot. |
| REQ-003 | Test | A request for a taken Slot gets message Slot Taken within 10 s. |
| REQ-004 | Test | The simulated Payment Provider receives one charge request within 10 s, including when the Customer selects Confirm twice. |
| REQ-005 | Test | The Booking exists within 10 s of approval. |
| REQ-006 | Test | The Slot is Free within [release time] of the decline. |
| REQ-007 | Test | The request is still Payment Pending just before [hold time], and is Expired by [hold time] plus [release time]. |
| REQ-008 | Test | See the full record above. |
| REQ-009 | Inspection | The Payment Log has the four items for each charge and refund made in the tests above. |
| REQ-010 | Test | The Reminder is sent between 24 h before the start and [reminder tolerance] later. |
| REQ-011 | Demonstration | The link is visible after a Booking is created. |
| REQ-012 | Test | At least [success share] % of participants who have never used the page finish within [patience limit]. |

## 9. Open items

| ID | Question | Who decides |
|---|---|---|
| OI-1 | What happens to the Deposit when a customer cancels? | Owner, after checking consumer law |
| OI-2 | Should a booking made less than 24 h ahead get a reminder? | Owner |
| OI-3 | What should happen if the refund request itself fails? | Owner and developer |
| OI-4 | How long are customer data and the Payment Log kept? | Owner, after checking privacy and tax law |

OI-1, OI-3 and OI-4 affect money or personal data, so they are L3 topics. By the rules of this guide, they must be closed before design starts. So must the open values of the L3 requirements.

## 10. What to notice

- Twelve requirements, and half are L3. All six are about money. That is where the analyst spent the time.
- REQ-011 is one line long, and that is enough.
- No value was filled in to make the document look finished. The register shows who must supply each one.
- The set is honest about what it does not know. A visible open item is better than a hidden assumption.
