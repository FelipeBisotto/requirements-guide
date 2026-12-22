# Functional patterns

Functional requirements describe what the system does. Pick the pattern that matches the situation, ask the questions, then fill in the template.

Functional requirements are where implementation starts, but not where planning ends. Before coding a feature, answer the [ten non-functional questions](non-functional.md#ten-questions-before-the-first-line-of-code) for it.

Fields in [square brackets] are values that you must supply, each with an [origin](values.md). Capitalized terms would be defined in the project glossary.

| Pattern | Situation |
|---|---|
| [F-1](#f-1-respond-to-an-event) | Something happens and the system must react |
| [F-2](#f-2-behave-according-to-a-state) | Behavior depends on a mode or state |
| [F-3](#f-3-handle-a-fault-or-invalid-input) | Something goes wrong |
| [F-4](#f-4-calculate-a-result) | The system derives a value |
| [F-5](#f-5-exchange-data) | Data crosses an interface |
| [F-6](#f-6-record-what-happened) | Someone needs evidence later |

## F-1 Respond to an event

**Ask**
- What exactly starts this? Who or what causes it?
- What should be visible or different afterwards?
- How long can the response take before it is useless?
- What if the event happens twice?

**Template:** When `<trigger>`, the `<system>` shall `<response>` within `<time>`.

- **Weak:** The system should let customers know about their order.
- **Better:** When the Carrier confirms delivery of an Order, the Order Service shall send the Delivery Notification to the Customer within [notification time].

**Origin of the value:** ask the stakeholder when the message stops being useful.

**Why it is better:** it names the trigger, the message, the recipient and the limit.

**Verify:** test. Simulate the confirmation and measure the time until the notification is sent.

## F-2 Behave according to a state

**Ask**
- Which modes exist, and how does the system enter and leave each one?
- What must keep working in this mode? What must stop?
- What if the condition is already true when the mode starts?

**Template:** While `<state>`, the `<system>` shall `<behavior>`.

- **Weak:** Users can't edit during maintenance.
- **Better:** While the Catalog is in Maintenance Mode, the Catalog Service shall reject each Product Update Request with status Maintenance.

**Why it is better:** it states an observable behavior, not an absence of behavior.

**Verify:** test. Enter Maintenance Mode, send an update of each type, then check the status and that the data is unchanged.

**Companion requirements:** how the mode starts and ends, and what still works during it.

## F-3 Handle a fault or invalid input

This is the pattern most often missing from specifications.

**Ask**
- What can fail, disappear, arrive late or arrive wrong?
- How long can the fault last before it matters?
- What should the system keep doing?
- Who needs to know, and what will they do about it?
- What happens when the fault ends?

**Template:** If `<unwanted condition>`, then the `<system>` shall `<response>` within `<time>`.

- **Weak:** The system shall handle sensor errors gracefully.
- **Better:** If the Climate Controller receives no valid Temperature Reading for [detection time], then the Climate Controller shall display the Sensor Fault Alert within [alert time].

**Origin of the values:** calculate how long the process can run without a reading before it leaves its safe range. Detection, alert and human reaction must fit in that time.

**Why it is better:** *errors* becomes a detectable condition, and *gracefully* becomes a visible response.

**Verify:** test. Disconnect the sensor and send out-of-range values. Measure each alert time.

**Companion requirements:** the fallback behavior during the fault, and recovery after it. Define *valid* in the glossary.

## F-4 Calculate a result

**Ask**
- Which inputs, from which source?
- Which formula or rule, and who owns it?
- What precision and rounding?
- What happens at the limits, such as zero, empty or maximum?

**Template:** When `<trigger>`, the `<system>` shall calculate `<result>` according to `<defined rule>`.

- **Weak:** The system shall calculate shipping correctly.
- **Better:** When the Customer confirms the Delivery Address, the Checkout Service shall calculate the Shipping Cost according to Table 3, Shipping Rates.

**Why it is better:** *correctly* now has a reference that someone owns. Complex logic belongs in a table or model, not in a long sentence (R23).

**Verify:** test. Use known cases from the table, including each boundary between rate bands.

## F-5 Exchange data

**Ask**
- Who sends, who receives, and who starts the exchange?
- What data, in what format, unit and version?
- How often, and how much?
- What if the other side does not answer, or sends the same message twice?

**Template:** When `<trigger>`, the `<system>` shall send `<data item>` to `<receiver>` in accordance with `<interface definition>` within `<time>`.

- **Weak:** The system shall integrate with the ERP.
- **Better:** When an Invoice is issued, the Billing Service shall send the Invoice Record to the ERP in accordance with ICD-04 within [sending time].

**Origin of the value:** the interface agreement, or the time when the receiver first needs the data.

**Why it is better:** *integrate* could mean anything. Here, the data, the direction and the contract are clear.

**Verify:** test against a simulator of the receiver. Inspect the message against ICD-04.

**Companion requirements:** timeout, retry and duplicate handling, written with F-3.

## F-6 Record what happened

**Ask**
- Who will read this record, and to answer what question?
- Which events, and which details of each one?
- How long must it be kept?
- Does it contain personal or sensitive data?

**Template:** When `<event>`, the `<system>` shall record `<data items>` in `<record>`.

- **Weak:** The system shall log everything important.
- **Better:** When a User changes an Access Role, the Identity Service shall record the User identifier, the previous role, the new role and the UTC time in the Audit Log.

**Why it is better:** a reviewer can check four named items. *Important* could not be checked.

**Verify:** test. Change a role, then compare the Audit Log entry with the action.

**Companion requirements:** retention time, who can read the record, and protection against changes.
