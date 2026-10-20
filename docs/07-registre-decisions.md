# 07 - Decision Register

> **Purpose:** record the technical decisions taken by the team, so that a
> question that has already been closed is not reopened every week, and so that
> every decision can be justified at the final presentation.
>
> **How to use it**
> - Maintained by the two repository maintainers (see [CONTRIBUTING.md](../CONTRIBUTING.md), Section 2).
> - Add an entry **as soon as a decision is taken**, not later: a decision that
>   is not written down will be argued again in two weeks.
> - Anything between angle brackets — `<like this>` — is a placeholder. Fill it
>   in, or delete the line. Never leave an invented value in this file.
> - When a decision is reversed, do not delete the old entry: set its status to
>   `Superseded by D-XX` and create the new one. The history is the point.

---

## 1. Decision index

Keep this table up to date: it is what people read first.

| ID | Title | Status | Date |
| :--- | :--- | :--- | :--- |
| D-01 | <short title> | <Proposed / Accepted / Superseded by D-XX> | <date> |

## 2. Entry template

Copy this block at the end of Section 3, and give the entry the next number.

```text
### D-XX — <Short title>

- **Date:** <YYYY-MM-DD>
- **Status:** <Proposed | Accepted | Superseded by D-XX>
- **Decided by:** <names>
- **Context:** What problem does this solve? What made the decision necessary?
- **Options considered:** A / B / C — with the main advantage and drawback of each.
- **Criteria:** How were the options compared? (cost, mass, complexity, availability, risk…)
- **Decision:** The chosen option, in one sentence.
- **Justification:** Why this option and not the others?
- **Consequences & risks:** What becomes harder or riskier because of this choice?
- **Documentation to update:** Which other files must be edited as a result?
```

**Writing the justification:** it is written for the jury and for the future
team member who asks "why did we choose this?". "Because it was the cheapest
we found" is not a justification; "the price difference was below 10% of the
battery budget, and the other option was unavailable" is.

---

## 3. Decisions

### D-01 — <Short title>

- **Date:** <YYYY-MM-DD>
- **Status:** <Proposed / Accepted / Superseded by D-XX>
- **Decided by:** <names>
- **Context:** <What problem does this solve? What made the decision necessary?>
- **Options considered:**
  - *<Option A>* — <main advantage> / <main drawback>
  - *<Option B>* — <main advantage> / <main drawback>
  - *<Option C>* — <main advantage> / <main drawback>
- **Criteria:** <How were the options compared?>
- **Decision:** <The chosen option, in one sentence.>
- **Justification:** <Why this option and not the others?>
- **Consequences & risks:** <What becomes harder or riskier because of this choice?>
- **Documentation to update:** <Which other files must be edited as a result?>

---

## 4. Where the decisions come from

The technical content of these documents feeds this register:

| Document | What must be recorded here |
| :--- | :--- |
| [05-choix-techniques.md](05-choix-techniques.md) | Every component selection, and every trade-off study |
| [02-exigences.md](02-exigences.md) | Every requirement that is clarified, narrowed, or renegotiated |
| [04-architecture-systeme.md](04-architecture-systeme.md) | Every architectural choice (bus, protocol, partition of the software) |
| [06-planning.md](06-planning.md) | Every question of Section 2 that gets answered |
| [08-journal-essais.md](08-journal-essais.md) | Every test result that changes a design assumption |

**A decision that only exists in someone's head, or in a messaging app, does not
exist.** If the team has to argue it again in three weeks, it was not a
decision — it was a discussion.
