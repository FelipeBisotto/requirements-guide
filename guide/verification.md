# Verification

Decide how you will prove a requirement while you write it. If you cannot describe the proof, the statement is not finished.

## Two different questions

| | Question | Checked against |
|---|---|---|
| **Verification** | Did we build it as specified? | The requirements |
| **Validation** | Did we specify and build what people need? | The needs |

A system can pass every test and still disappoint its users. You need both answers.

## Four methods

| Method | How | Good for | Example |
|---|---|---|---|
| **Inspection** | Look at it | Content, presence, documents | The receipt shows the tax number |
| **Analysis** | Calculate or reason from data | What cannot be tested directly | Monthly availability |
| **Demonstration** | Operate it and observe | Visible behavior without fine measurement | A user completes a booking |
| **Test** | Operate it under control and measure | Times, limits, faults | [share] % of queries within [maximum wait] |

Choose the simplest method that would convince someone who doubts the result.

## Write a pass criterion

A pass criterion says what is done, under which conditions and what result counts as a pass.

- **Weak:** Test the response time.
- **Better:** With [peak users] simulated users for [peak duration], at least [share] % of stock queries return within [maximum wait].

Include the boundary. For a time limit, check just before and just after it.

## Requirements and automated tests

Put the requirement ID in the name or a comment of the test. Any language allows this:

```
test "REQ-003 rejects a booking for a slot that is taken"
```

A text search for `REQ-003` then finds the requirement, the test and often the code. For many small projects, that is enough traceability.

Acceptance criteria can be derived from the same statement:

```
Given  the 10:00 Slot already has a Booking
When   a Customer confirms a Booking Request for the 10:00 Slot
Then   the Booking Service rejects it with message Slot Taken within [maximum wait]
```

## Verification matrix

| Requirement | Level | Method | Pass criterion | Evidence | Status |
|---|---|---|---|---|---|
| REQ-003 | L2 | Test | Second request rejected within [maximum wait] | Link to the test run | Planned |

Use *Planned*, *Passed* or *Failed*. Only write *Passed* with a link to the evidence.

## Two checks on the whole set

- **Forward:** does each need lead to at least one requirement, and each requirement to a verification?
- **Backward:** does each requirement lead back to a need? If not, either a need is missing or the requirement is unnecessary.
