# 08 - Test Log

> **Purpose:** record every test performed on the prototype — the procedure
> that was followed, the results obtained, and any incident. A test that is
> not written here is a test that will be questioned during the final
> presentation.
>
> **How to use it**
> - Maintained by the two repository maintainers (see [CONTRIBUTING.md](../CONTRIBUTING.md), Section 2).
> - One test = one block, copied from the template in Section 3.
> - Anything between angle brackets — `<like this>` — is a placeholder. Fill it
>   in, or delete the line. Never leave an invented value in this file: a
>   missing measurement is honest, a wrong one is not.
> - A test is not finished until its result is written here — a result that
>   stays in a notebook or a message is a result the team will not find again.

---

## 1. Safety rules — read before any test

These rules come from [CONTRIBUTING.md](../CONTRIBUTING.md), Section 11, and are
not negotiable.

1. **Motor tests are run with the propellers removed.** No exception.
2. **Flight tests happen in a clear area only**, under the safety procedure
   validated with the project supervisor.
3. **A successful compilation or a simulation is not a proof of flight safety.**
   Validation is progressive: bench test → tethered hover → first free flight.
4. **At the slightest abnormal behaviour, cut the thrust immediately**, then
   write down what happened.
5. **Never fly alone.** A second person must be present and in charge of the area.
6. **Respect the range limits.** The drone is a prototype, not a racing quad.
   Test it close to the ground.
7. **A damaged component is replaced, not reused**, until its cause is
   understood.

## 2. Test index

| ID | Date | Test | Type | Result | Incident |
| :--- | :--- | :--- | :--- | :--- | :--- |
| TEST-01 | <date> | <short title> | <type> | <Pass / Fail / Inconclusive> | <incident ID or —> |

**Test types:** `Bench (no props)` · `Tethered hover` · `Free flight` ·
`Measurement` · `Simulation`

## 3. Test template

Copy this block for each test.

```text
### TEST-XX — <Short title>

- **Date:** <YYYY-MM-DD>
- **Performed by:** <names>
- **Type:** <Bench (no props) | Tethered hover | Free flight | Measurement | Simulation>
- **Goal:** What are we trying to check or measure?
- **Preconditions:** Configuration of the aircraft, battery state, weather, area.
- **Procedure:**
  1. <step>
  2. <step>
- **Results:** <Observed values, measurements, screenshots attached>
- **Conclusion:** <Pass / Fail / Inconclusive> — and why.
- **Follow-up:** <What must be changed or tested next?>
```

**Writing the results:** write the measured numbers, not "it worked fine". A
result that cannot be checked later is not a result. If a measurement was not
taken, say so — "not measured" is a valid line.

## 4. Tests performed

### TEST-01 — <Short title>

- **Date:** <YYYY-MM-DD>
- **Performed by:** <names>
- **Type:** <type>
- **Goal:** <goal>
- **Preconditions:** <preconditions>
- **Procedure:**
  1. <step>
- **Results:** <results>
- **Conclusion:** <Pass / Fail / Inconclusive> — <why>
- **Follow-up:** <follow-up>

---

## 5. Incident log

Incidents are recorded here in addition to the test that produced them, so that
they are easy to find later. A documented incident is worth far more than a
silent one: it shows the team knows what it is doing.

| ID | Date | Description | Severity | Action taken | Status |
| :--- | :--- | :--- | :--- | :--- | :--- |
| INC-01 | <date> | <what happened, in one or two lines> | <Minor / Major / Critical> | <what was done immediately> | <Open / Closed> |

**Severity levels:**

- **Minor** — no damage, no risk, behaviour corrected during the test.
- **Major** — loss of control, unexpected behaviour, or damage to a component.
  The test stops immediately and the aircraft is inspected before any further
  test.
- **Critical** — risk of injury or fire. The test stops, the battery is
  disconnected, and the incident is reported to the supervisor the same day.

**A major or critical incident is also a project event:** check whether it
changes a design assumption. If it does, write the resulting decision in
[07-registre-decisions.md](07-registre-decisions.md).
