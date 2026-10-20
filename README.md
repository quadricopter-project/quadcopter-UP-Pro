# QUADRICOPTER-PROJECT

> **Pedagogical Unit project (UP) - Engineering program**<br />
> design, build, and program a functional automated and remote-controlled quadricopter drone prototype

## 👋 How the team works with this repository

**This repository is the single source of truth for the project.** It holds the
project state, the decisions, and the test results.

**You do not need to know Git, and you do not need to install anything.**

- **You want to know where the project stands?** Read this page, then the task board in `docs/06-planning.md`.
- **You have a question, or something blocks you?** [Open an Issue](#how-to-report-something-no-git-required) — it takes two minutes, from a phone, and you do **not** need to know anything about Git.
- **You want to know what has been decided and why?** The decision register in `docs/07-registre-decisions.md`.
- **You are one of the two repository maintainers?** Read [CONTRIBUTING.md](CONTRIBUTING.md).


## 📖 Project's presentation

In response to the growing need for compact aerial and autonomous systems (industrial inspection, mapping, precision agriculture, surveillance), this project adopts a comprehensive system engineering approach. The main objective is to design, build, and program a stable, secure, and cost-effective flying platform from the ground up.

This repository hosts all documentation, design studies (schematics, CAD), and the embedded source code enabling the quadcopter to maintain a stabilized hover and follow basic flight trajectories.

## 🎯 Objectives & Specifications

The proposed solution must ensure controlled flight to carry a payload or perform a surveillance mission, strictly adhering to the following constraints:

<ul>
    <li>
        *<strong>Safety (Fail-safe):</strong>* Automated, hazard-free emergency landing in the event of radio signal loss.
    </li>
    <li>
        *<strong>Endurance:</strong>* Sustain real-world flight conditions for a minimum duration of 15 minutes.
    </li>
    <li>
        *<strong>Ergonomics:</strong>* Intuitive radio controller handling to facilitate piloting.
    </li>
    <li>
        *<strong>Performance (TWR):</strong>* Minimum Thrust-to-Weight Ratio $\geq$ 2:1.
    </li>
    <li>
        *<strong>Visibility:</strong>* Color scheme and casing designed for optimal visual tracking of the aircraft during flight.
    </li>
</ul>

## 👥 The team

Project supervised by <strong>Mr. Koné Siriky</strong> (Project Sponsor / <strong>Maître d'ouvrage</strong>).

| Member                                            | Project Role                               |
| :------------------------------------------------ | :----------------------------------------- |
| <strong>Anon Christ Messi</strong>                | Project Manager & System Integration       |
| <strong>Kouadio Kotokoun Koffi Mangnanti</strong> | Embedded C Development & Flight Control    |
| <strong>Meledje Elmira Lyne-Angela</strong>       | Mechanical Engineering & CAD               |
| <strong>Boni Ghislain</strong>                    | Electronics, Powertrain & Power Management |
| <strong>Kouame Gedeon Prince</strong>             | Telemetry, Radio Control & Flight Testing  |

(<strong>Note: These roles are temporarily assigned and can be adjusted based on the project evolution</strong>).

## 📐 Architecture & Block Diagrams

System master schematics are currently being digitized and will be uploaded to this section.

<ul>
    <li>
        [ ]*<strong>Global System Block Diagram:</strong>* Overview of system interactions (Power, Processing, Actuators).
    </li>
    <li>
        [ ]*<strong>User Perspective:</strong>* Control interfaces, visual/telemetry feedback, and human-machine interaction loop.
    </li>
    <li>
        [ ]*<strong>Designer Perspective:</strong>* Hardware architecture (Microcontroller, ESCs, IMU) and software architecture (PID loops, sensor data acquisition).
    </li>
</ul>

## 📊 Project Status

<ul>
    <li>
        [x] *<strong>Phase 1: Scoping & Specifications</strong>* (Requirements definition, specifications document)
    </li>
    <li>
        [ ] *<strong>Phase 2: Study & Sizing</strong>* (Thrust calculations, motor, propeller, battery, and ESC selection).
    </li>
    <li>
        [ ] *<strong>Phase 3: Modeling & Hardware Design</strong>*
    </li>
    <li>
        [ ] *<strong>Phase 4: Software Development</strong>* (Flight controller firmware, motor mixing, fail-safe protocols).
    </li>
    <li>
        [ ] *<strong>Phase 5: Assembly & System Integration</strong>*
    </li>
    <li>
        [ ] *<strong>Phase 6: Ground Testing, Calibration, & Flight Tests</strong>*
    </li>
</ul>

## 📨 How to report something (no Git required)

Open the **Issues** tab → **New issue** → write a title and a few lines → **Create issue**.

Use one of these prefixes so everyone can filter:

| Prefix | Use it for |
| :--- | :--- |
| `❓ Question` | You need information from the team |
| `⚠️ Blockage` | Something prevents you from working |
| `📌 Information` | You found something the team should know |
| `✅ Task done` | You finished something |

**You do not need write access to the repository for this**: opening and
commenting on an Issue works with a plain browser, on a phone too. The documents
themselves are written by the two repository maintainers — a deliberate choice,
so that nobody has to learn Git to take part in the project. If you would like to
write in the repository as well, say so: write access can be granted, and the
website alone is enough to make a contribution.

## 🔗 Useful Links & Documentation

- [`docs/01-cadrage.md`](docs/01-cadrage.md) — Project charter, governance, and scope
- [`docs/02-exigences.md`](docs/02-exigences.md) — Requirements table and validation methods
- [`docs/03-analyse-fonctionelle/`](docs/03-analyse-fonctionelle/) — Functional analysis and block diagrams
- [`docs/04-architecture-systeme.md`](docs/04-architecture-systeme.md) — Hardware and software architecture
- [`docs/05-choix-techniques.md`](docs/05-choix-techniques.md) — Trade-off studies and component selection
- [`docs/06-planning.md`](docs/06-planning.md) — Task board, open questions, deadlines
- [`docs/07-registre-decisions.md`](docs/07-registre-decisions.md) — Decision register: what was decided, and why
- [`docs/08-journal-essais.md`](docs/08-journal-essais.md) — Test log and incident log
- [`CONTRIBUTING.md`](CONTRIBUTING.md) — The rules of the team

> **Documents 06, 07 and 08 are templates.** They contain the structure and the
> rules, not the content. Anything written between angle brackets — `<like
> this>` — is a placeholder to be filled in by the team, or deleted.
> **Never leave an invented value in these files:** an empty cell is honest, a
> wrong cell is not, and a number nobody measured will be challenged during
> the final presentation. Once a placeholder is filled, it becomes a project
> fact, and must stay consistent with the other documents.

## ❓ Questions to settle with the project supervisor

These points are still open, and they block technical decisions. They are
tracked in the task board (`docs/06-planning.md`).

1. **Is 15 minutes of flight realistic?** A quadcopter of this weight usually flies 8-12 minutes. More flight time means a heavier battery, which means more thrust and more power.
2. **Is using an existing flight controller board allowed?** Or must the board be designed by the team?
3. **Is autonomous trajectory following required**, or is stabilized hover plus manual piloting enough?
4. **Is GPS mandatory?** It adds cost, weight, and complexity.
5. **What is the budget and the deadline?** These drive the motor, propeller, and battery selection.
6. **Are flight tests planned, and under which safety conditions?**

---

<strong>Project realized as part of the engineering cycle.</strong>
