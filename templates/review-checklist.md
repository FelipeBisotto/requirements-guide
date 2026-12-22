# Review checklist

Rule numbers refer to the [writing rules](../guide/writing-rules.md).

## Each statement

- [ ] The subject is the responsible system, in active voice (R2, R3)
- [ ] It has one obligation, with `shall` (R18, R19)
- [ ] It has no vague words (R7)
- [ ] It has no escape routes or open lists (R8, R9)
- [ ] Conditions are explicit, and it is clear if all or any apply (R27, R28)
- [ ] Values have units and limits (R6, R33, R34)
- [ ] Every number has a recorded [origin](../guide/values.md)
- [ ] Special terms are in the glossary and used consistently (R4, R36)
- [ ] It makes sense when read alone (R24, R25)
- [ ] It describes a result, unless the design is a real constraint (R31)
- [ ] You can describe how it would fail

## Trigger and state

- [ ] `When` is used for a moment, and `While` for a period
- [ ] It still works if the condition is already true at the start

## By level

**Every level**
- [ ] Source and verification method are recorded

**L2 and L3**
- [ ] The rationale and pass criterion are recorded
- [ ] The main fault and the boundary cases are covered
- [ ] Someone other than the author has reviewed it

**L3**
- [ ] Repeated, simultaneous, late and unauthorized events are covered
- [ ] Recovery is covered
- [ ] The rationale explains each value
- [ ] The stakeholder who carries the risk has accepted it

## The whole set

- [ ] Each need has at least one requirement
- [ ] Each requirement leads back to a need
- [ ] No two requirements conflict or repeat each other (R30)
- [ ] Each quality characteristic was considered
- [ ] Non-functional requirements were defined before implementation, beside the features they affect
- [ ] Business rules still hold with simultaneous, repeated and delayed requests
- [ ] Each `[TBD]` has an owner
