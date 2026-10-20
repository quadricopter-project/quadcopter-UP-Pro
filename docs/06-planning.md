# 06 - Project Plan & Task Tracking

> **This file is the project's task board.** It answers three questions:
> where are we, what is being worked on, and what is blocked.
>
> **How to use it**
> - Maintained by the two repository maintainers (see [CONTRIBUTING.md](../CONTRIBUTING.md), Section 2).
> - Read it when you want to know the state of the project.
> - Anything written between angle brackets — `<like this>` — is a placeholder.
>   Fill it in, or delete the row if it does not apply. Do not leave invented
>   values in this file: an empty cell is honest, a wrong cell is not.
> - One change per commit, so the history stays readable:
>   `docs: update task board — T-XX in progress`.

---

## 1. Current status

The phases below come from the project plan in `README.md`. Update the status
and the target date as the project advances.

| Phase | Description | Status | Target date |
| :--- | :--- | :--- | :--- |
| Phase 1 | Scoping & specifications | Done | — |
| Phase 2 | Study & sizing (thrust, motor, propeller, battery, ESC) | <Todo / In progress / Done> | <date> |
| Phase 3 | Modeling & hardware design (CAD, schematics) | <status> | <date> |
| Phase 4 | Software development (firmware, mixing, fail-safe) | <status> | <date> |
| Phase 5 | Assembly & system integration | <status> | <date> |
| Phase 6 | Ground testing, calibration & flight tests | <status> | <date> |

## 2. Open questions for the project supervisor

Questions that block a technical decision belong here, so that nobody has to
remember them alone. A question is **closed** when the answer is written down
in the [decision register](07-registre-decisions.md).

| ID | Question | Why it matters | Blocks | Status |
| :--- | :--- | :--- | :--- | :--- |
| Q1 | <question> | <why it matters> | <phase or task ID> | Open |

*Where do good questions come from?*
- The requirements in [02-exigences.md](02-exigences.md) that are not yet
  covered by a validation method.
- The placeholders left in [05-choix-techniques.md](05-choix-techniques.md)
  (`not decided yet`, `XS`, `estimated`).
- The constraints listed in [01-cadrage.md](01-cadrage.md), Section 4.

## 3. Task board

Status legend: `Todo` → `In progress` → `Blocked` → `Done`

| ID | Task | Owner | Phase | Status | Notes |
| :--- | :--- | :--- | :--- | :--- | :--- |
| T01 | <task> | <name> | <phase> | Todo | <notes, links, dependencies> |
| T02 | <task> | <name> | <phase> | Todo | <notes> |
| T03 | <task> | <name> | <phase> | Todo | <notes> |
| T04 | <task> | <name> | <phase> | Todo | <notes> |
| T05 | <task> | <name> | <phase> | Todo | <notes> |

**Naming a task:** one line, starting with a verb — "Size the battery",
"Digitize the global synoptic diagram". If it takes more than one line to
describe, split it.

**Dependencies:** if a task cannot start before another one, write the
blocking task ID in the Notes column, e.g. `Depends on T01`.

**Closing a task:** when it is done, move the result into the document it
belongs to (a calculation in [05-choix-techniques.md](05-choix-techniques.md),
a decision in [07-registre-decisions.md](07-registre-decisions.md), a test in
[08-journal-essais.md](08-journal-essais.md)), then set the status to `Done`
and reference that document in the Notes column.

## 4. Roles

The list of members is in `README.md`, section *The team*. This table records
who is responsible for which domain, and who can take over if someone is
unavailable.

| Member | Domain | Backup |
| :--- | :--- | :--- |
| <name> | <domain> | <name> |
| <name> | <domain> | <name> |

> A domain with no backup is a risk: it becomes a blocking point for the team.

## 5. Deadlines

| Milestone | Date | Comment |
| :--- | :--- | :--- |
| <milestone> | <date> | <comment> |
| <milestone> | <date> | <comment> |

## 6. How to update this file

1. The two repository maintainers edit it directly, on a branch, then open a
   Pull Request (or a direct edit for a minor change).
2. One status change per commit, with a message like
   `docs: update task board — T03 in progress`.
3. When a question in Section 2 is answered, close it **and** write the
   decision in [07-registre-decisions.md](07-registre-decisions.md).

**Related documents:** [02-exigences.md](02-exigences.md) ·
[07-registre-decisions.md](07-registre-decisions.md) ·
[08-journal-essais.md](08-journal-essais.md) ·
[README.md](../README.md)
