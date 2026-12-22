# Requirement template

Copy the block below. The first group is needed at every [criticality level](../guide/criticality-levels.md).

```markdown
### REQ-000 <Short title>

**Statement:** <While state,> <when trigger,> the <system> shall <response> <measure>.

- **Type:** <Functional | Performance | Security | ...>
- **Level:** <L1 | L2 | L3>
- **Source:** <Need ID, person, law or document>
- **Verification method:** <Inspection | Analysis | Demonstration | Test>

<!-- Add for L2 and L3 -->
- **Rationale:** <Why it exists>
- **Origin of values:** <For each number: decision, measurement, law or standard, research, or calculation, with evidence>
- **Pass criterion:** <Conditions and result that count as a pass>
- **Related unhappy paths:** <REQ IDs>
- **Reviewed by:** <Name, date>

<!-- Add for L3 -->
- **Worst consequence:** <What happens if this is not met>
- **Accepted by:** <Stakeholder who carries the risk, date>
```

IDs, sources and rationales are explained in [Fundamentals](../guide/fundamentals.md#part-1-keeping-track).

Never reuse the ID of a deleted requirement. Mark it as *Deleted*, so that old references do not point to something else.
