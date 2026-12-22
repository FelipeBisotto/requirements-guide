# Walkthrough: an online store, step by step

From a short idea to requirements that are ready to implement. Follow the same steps with your own project.

The store and the owner are fictional. Values that only the owner could give stay as [named fields], because a made-up number would teach the wrong habit. In your project, you replace them with real data.

| Step | Result |
|---|---|
| [1](#step-1-start-with-the-idea) | The idea in plain words |
| [2](#step-2-list-the-features) | A list of features, including missing ones |
| [3](#step-3-ask-before-writing) | Answers, and values with an owner |
| [4](#step-4-write-the-needs-and-the-glossary) | Needs and shared vocabulary |
| [5](#step-5-write-one-requirement-slowly) | One requirement, improved in passes |
| [6](#step-6-look-for-unhappy-paths) | Faults and exceptions |
| [7](#step-7-add-the-non-functional-requirements) | Load, capacity, security and availability |
| [8](#step-8-put-the-set-together) | The full set |
| [9](#step-9-check-that-it-is-ready) | A decision: start or not |
| [10](#step-10-move-to-implementation) | Tasks and tests that carry the IDs |

## Step 1: Start with the idea

Write it the way the owner says it. Do not correct it yet.

> "I make candles and want to sell them online. People search for a product, put it in a cart and pay by card. I pack and ship the orders. I also want discount coupons."

You can record this with the [product brief template](../templates/product-brief.md).

## Step 2: List the features

Take the actions out of the text. Then ask what must exist for them to work.

| Feature | In the idea? | Level | Why this level |
|---|---|---|---|
| Search | Yes | L2 | A main task, easy to correct |
| Cart and stock | Yes | L2 | A wrong result can be noticed and corrected |
| Payment | Yes | L3 | Money |
| Coupons | Yes | L3 | Money |
| Shipping notice | Implied | L2 | The customer depends on it |
| Cancellation and refund | **No** | L3 | Money, and nobody mentioned it |

The last line is the most valuable one. The idea describes only what happens when all goes well.

## Step 3: Ask before writing

| Question | Owner's answer |
|---|---|
| How many people at the same time, on the busiest day? | "The access log from last December shows [measured peak]. We expect [growth] % more." |
| For how many years should we plan, and why? | "[planning period]. That is when my hosting contract ends." |
| How much data will exist by then? | "I add [new products] products and get [new orders] orders a month." |
| How long can a search take? | "I do not know." |
| What if two people want the last candle? | "Whoever starts paying first keeps it for [hold time]. That covers the slowest payments I have seen." |
| Does the coupon apply to shipping? | "No, only to the products." |
| Can someone use two coupons, or the same one twice? | "One per order, and each customer uses it once." |
| Can an order be cancelled? | "Until I ship it. Then I refund everything." |
| How long can the store be offline? | "[tolerable hours] a month. I can catch up on that many orders by hand." |
| Who handles card data? | "The payment company. I do not want to touch it." |

Three things to notice:

- **Each value has a reason.** The planning period is the length of a contract, not a round number chosen by the analyst.
- **The owner does not calculate.** They give what they know, such as orders per month. The analyst calculates the rest and shows the formula.
- **"I do not know" is a good answer.** It sends the analyst to a published source, or to a measurement, and not to an invention.

Turn the answers into a value register:

| Value | Origin | Basis |
|---|---|---|
| `[peak customers]` | Calculation | [measured peak] x (1 + [growth] / 100) |
| `[planned products]` | Calculation | Products today + [new products] x months in [planning period] |
| `[planned orders]` | Calculation | Orders today + [new orders] x months in [planning period] |
| `[availability]` | Calculation | 100 x (1 - [tolerable hours] / hours in the month) |
| `[hold time]` | Stakeholder decision | The slowest payment observed by the owner |
| 1 s | Published research | Limit for an uninterrupted flow of thought, [Nielsen Norman Group](https://www.nngroup.com/articles/website-response-times/). Used for results on the page. |
| 10 s | Published research | Outer limit for keeping attention, same source. Used where an external payment service is involved, and for the final steps of a purchase. |
| `[share]` | Stakeholder decision | How many slow searches are acceptable. For reference, Google assesses web page loading at the [75th percentile](https://web.dev/articles/defining-core-web-vitals-thresholds). |
| `[release time]` | Stakeholder decision | How long a product may look sold out when it is not |
| `[refund request time]` | Stakeholder decision | How long money may be held for an order that will not ship. Check the law and the Payment Provider's contract. |
| `[notification time]` | Stakeholder decision | When the message stops being useful |

The published limits are a starting point. The owner still has to accept them.

## Step 4: Write the needs and the glossary

| ID | Need |
|---|---|
| N-1 | The customer needs to find a product quickly, so that they do not give up. |
| N-2 | The owner needs to sell only what is in stock, so that every paid order can be shipped. |
| N-3 | The customer and the owner need each charge to be right, so that there are no disputes. |
| N-4 | The owner needs to offer controlled discounts, so that promotions do not cause a loss. |
| N-5 | The customer needs to know when the order is on its way, so that they can receive it. |
| N-6 | The customer needs to keep their orders private. |

| Term | Definition |
|---|---|
| **Available Stock** | The Stock Level of a Product minus its reserved quantity. |
| **Reservation** | A quantity of each Product in a Cart that is held for one Customer. |
| **Product Subtotal** | The sum of price times quantity for each Product, before discount and shipping. |
| **Order Total** | The Product Subtotal, minus the discount, plus the Shipping Cost. |
| **Coupon** | A code with a discount percentage, a start time and an end time, both in the owner's time zone. |
| **Valid Coupon** | A Coupon that is between its start and end times, and that is not in another Order of the same Customer that is Paid or awaiting a payment result. |
| **Valid Order** | An Order with an active Reservation, and with either no Coupon or a Valid Coupon. |
| **Paid** | The state of an Order whose charge was approved in time. |
| **Shipped** | The state of an Order that the owner has handed to the carrier. |

Notice how much of the thinking went into defining *Valid Coupon*. The requirement itself becomes short.

## Step 5: Write one requirement slowly

Take the sentence "customers can use discount coupons" and improve it in passes.

| Pass | Question | Statement |
|---|---|---|
| 0 | - | Customers can use discount coupons. |
| 1 | Who is responsible? | The Store shall accept discount coupons. |
| 2 | When does it happen? | When the Customer applies a coupon, the Store shall give a discount. |
| 3 | What exactly happens? | When the Customer applies a **Valid Coupon**, the Store shall **reduce the Product Subtotal by the Coupon percentage**. |
| 4 | How much is enough? | When the Customer applies a Valid Coupon, the Store shall reduce the Product Subtotal by the Coupon percentage, **with the discount rounded half up to the cent, within 1 s**. |
| 5 | Can it fail by halves? | No. It is one calculation, so it stays as one statement. |

Now test it with a number. This price and this percentage were chosen for a reason: together they give exactly half a cent, the case where rounding rules disagree. A 10 % coupon on $34.95 gives $3.495, which is rounded to **$3.50**. The new subtotal is **$31.45**. If two people calculate different values, the statement is not ready.

Then complete the record:

> ### REQ-011 Apply a coupon
>
> **Statement:** When the Customer applies a Valid Coupon, the Store shall reduce the Product Subtotal by the Coupon percentage, with the discount rounded half up to the cent, within 1 s.
>
> - **Type:** Functional
> - **Level:** L3
> - **Source:** N-4, conversation with the owner
> - **Rationale:** the owner wants the discount on products only. The limit of 1 s comes from the value register. The rounding rule is a proposal: "half up" must be confirmed with the owner's accountant.
> - **Worst consequence:** customers are charged the wrong amount.
> - **Verification method:** Test
> - **Pass criterion:** 10 % on $34.95 gives a subtotal of $31.45 within 1 s, and the Shipping Cost does not change.
> - **Related unhappy paths:** REQ-012, REQ-013, REQ-014
> - **Reviewed by:** pending
> - **Accepted by:** pending

## Step 6: Look for unhappy paths

Apply the prompts from [Asking the right questions](../guide/elicitation.md#find-what-nobody-mentions) to the coupon.

| Prompt | Finding | Result |
|---|---|---|
| Limits | The coupon has ended or has not started | REQ-012 |
| Repeated | The customer applies a second coupon | REQ-013 |
| Late | It was valid in the cart, but not at payment | REQ-014 |
| Simultaneous | The customer opens two orders with the same coupon | Covered by the definition of Valid Coupon |
| Undo | The customer cancels. Is the coupon usable again? | Open item OI-1 |

Not every finding becomes a requirement. Some improve a definition, and others become a question.

## Step 7: Add the non-functional requirements

The answers from step 3 already have the values. Use the [non-functional patterns](../guide/non-functional.md) to write them.

| Answer | Requirement |
|---|---|
| Peak customers, and the published limit for a search | REQ-017 |
| Products and orders at the end of the planning period | REQ-018 |
| Orders are private | REQ-019 |
| Tolerable hours offline | REQ-020 |

This happens **before** implementation. REQ-005, for example, is a simple rule until [peak customers] customers try to buy at once. A developer who knows about the load writes it differently.

## Step 8: Put the set together

### Functional

| ID | Level | Statement | Need |
|---|---|---|---|
| REQ-001 | L2 | When the Customer submits a Search Term, the Store shall display each Product whose name or description contains the Search Term. | N-1 |
| REQ-002 | L2 | If no Product matches the Search Term, then the Store shall display the No Results message. | N-1 |
| REQ-003 | L2 | When the Customer starts Checkout with each quantity in the Cart within the Available Stock, the Store shall create a Reservation of [hold time] for the Cart. | N-2 |
| REQ-004 | L2 | If the Customer starts Checkout with a quantity above the Available Stock of a Product, then the Store shall return the Customer to the Cart with the Available Stock of that Product displayed. | N-2 |
| REQ-005 | L2 | The Store shall keep the reserved quantity of each Product less than or equal to its Stock Level. | N-2 |
| REQ-006 | L2 | If a Reservation reaches [hold time] and its Order is not Paid, then the Store shall release the Reservation within [release time]. | N-2 |
| REQ-007 | L3 | When the Customer confirms payment of a Valid Order, the Store shall request one charge of the Order Total from the Payment Provider within 10 s. | N-3 |
| REQ-008 | L3 | While the Reservation is active, when the Payment Provider approves the charge, the Store shall set the Order to Paid within 10 s. | N-3 |
| REQ-009 | L3 | If the Payment Provider approves the charge after the Reservation is released, then the Store shall request a full refund from the Payment Provider within [refund request time]. | N-2, N-3 |
| REQ-010 | L3 | If the Payment Provider declines the charge, then the Store shall display the Payment Declined message within 10 s. | N-3 |
| REQ-011 | L3 | When the Customer applies a Valid Coupon, the Store shall reduce the Product Subtotal by the Coupon percentage, with the discount rounded half up to the cent, within 1 s. | N-4 |
| REQ-012 | L3 | If the Customer applies a Coupon that is outside the definition of Valid Coupon, then the Store shall reject the Coupon with the reason displayed. | N-4 |
| REQ-013 | L3 | If the Customer applies a Coupon to an Order that already has one, then the Store shall reject the second Coupon with message One Coupon per Order. | N-4 |
| REQ-014 | L3 | If the Customer confirms payment of an Order that is no longer a Valid Order, then the Store shall return the Customer to the Cart with the reason displayed. | N-2, N-4 |
| REQ-015 | L2 | When the Owner sets an Order to Shipped, the Store shall send the Shipping Notification to the Customer within [notification time]. | N-5 |
| REQ-016 | L3 | When the Customer cancels a Paid Order that is waiting to be Shipped, the Store shall request a full refund from the Payment Provider within [refund request time]. | N-3 |

### Non-functional

| ID | Level | Type | Statement | Need |
|---|---|---|---|---|
| REQ-017 | L2 | Performance | While [peak customers] or fewer Customers are using the Store, the Store shall display the search results within 1 s for at least [share] % of searches. | N-1 |
| REQ-018 | L2 | Capacity | The Store shall meet REQ-017 with [planned products] Products and [planned orders] Orders stored. | N-1 |
| REQ-019 | L3 | Security | If a Customer requests an Order that belongs to another Customer, then the Store shall deny the request with status Forbidden. | N-6 |
| REQ-020 | L2 | Availability | The Store shall accept a Valid Order within 10 s for at least [availability] % of the minutes in each calendar month. | N-1 |

Every number and field above has a line in the value register from [step 3](#step-3-ask-before-writing).

### Constraint

| Constraint | Imposed by |
|---|---|
| The Payment Provider collects the card data on its own page. | Owner |

### Open items

| ID | Question | Who decides |
|---|---|---|
| OI-1 | Can a customer use the coupon again after cancelling? | Owner |
| OI-2 | What about returns after shipping? | Owner, after checking consumer law |
| OI-3 | How long are customer data kept? | Owner, after checking privacy law |
| OI-4 | What if the Payment Provider refuses a refund request? | Owner and developer |

## Step 9: Check that it is ready

| Check | Result |
|---|---|
| Each need has a requirement, and each requirement has a need | Yes |
| Main faults are covered | Yes |
| Every value has an origin | Yes, in the value register |
| Every field has a real value | **No**, the owner's data are still needed |
| Analyst's proposals were confirmed by the owner | **No**, including rounding and response times |
| L3 topics are closed | **No**, OI-1 to OI-4 |

**Decision:** the search function (REQ-001 and REQ-002) can start, because it has no open item and no missing value. Its performance targets (REQ-017 and REQ-018) need the owner's data first, before the search technology is chosen. Payment, coupons and cancellation also wait for the owner.

A specification does not need to be finished for work to begin. You need to know which part is ready.

## Step 10: Move to implementation

| Order | Task | Requirements | First tests to write |
|---|---|---|---|
| 1 | Search | REQ-001, REQ-002, REQ-017, REQ-018 | Match, no match, load with [peak customers] and the planned data volume |
| 2 | Stock reservation | REQ-003 to REQ-006 | Two customers start Checkout at once for a Product with a stock of 1, the smallest conflict possible, and one Reservation exists. Repeat with [peak customers] |
| 3 | Payment | REQ-007 to REQ-010, REQ-014 | Approved, declined, late, confirmed twice |
| 4 | Coupons | REQ-011 to REQ-013 | $34.95 with 10 %, ended coupon, second coupon |
| 5 | Shipping, cancellation and privacy | REQ-015, REQ-016, REQ-019 | Notification, refund, access by another customer |
| 6 | Operation | REQ-020 | Monitoring of accepted Orders |

Task 5 has the last tests of access, but the rule in REQ-019 applies from the first page that shows an Order.

Put the ID in the test name:

```
test "REQ-011 applies a 10 % coupon to $34.95 and gives $31.45"
```

If a test cannot be written from the statement alone, go back to step 5.

## Do it with your project

Fill in the [product brief](../templates/product-brief.md), then follow the steps yourself, or give the brief to the [requirements analyst agent](../agents/requirements-analyst.md).

For a second example that starts from an interview, see the [barbershop](barbershop-booking.md).
