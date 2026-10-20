# Contributing Guidelines

Thank you for contributing to the QUADRICOPTER-PROJECT repository!

This document defines the workflow and conventions used by the project team to collaborate efficiently and maintain consistent documentation and code.

It has two parts:

- **[Part 1 — For all team members](#part-1-for-all-team-members)** — how to take part in the project.
- **[Part 2 — For the repository maintainers](#part-2-for-the-repository-maintainers)** — the technical rules for writing in the repository.

---

# Part 1 — For all team members

This part is for everyone in the team, whatever your background.

## 1. The principle

**This repository is the single source of truth for the project.** Anything that is not written here does not officially exist: the project state, the decisions, the calculations, the test results.

Information also circulates in meetings and on messaging apps — and that is fine. But a decision that stays only in a conversation will be forgotten, and the team will argue it again three weeks later. If a decision concerns the project, it ends up in the repository.

## 2. Two ways to take part

You do not have to use Git, and you do not have to install anything.

### Reporting — the Issues tab

The **Issues** tab is where the team asks questions, records problems, and tracks what remains to be done. It works from a browser, on a phone, in two minutes, and it needs no technical knowledge.

To report something:

1. Open the **Issues** tab at the top of the repository.
2. Click **New issue**.
3. Give it a title that starts with the right prefix, so the team can filter:

   | Prefix | Use it for |
   | :--- | :--- |
   | `❓ Question` | You need information from the team |
   | `⚠️ Blockage` | Something prevents you from working |
   | `📌 Information` | You found something the team should know |
   | `✅ Task done` | You finished something |

4. Describe it in a few lines: what you need, what you found, or what you did.
5. Click **Create issue**.

A maintainer picks it up, answers, and turns it into a task if it needs one. Commenting on an existing Issue works the same way.

There are no stupid questions. The Issues tab is the project's question box — using it is a good habit, not a weakness.

### Reading — the documentation

Everything the team has produced is in the `docs/` folder, in reading order:

| Document | Content |
| :--- | :--- |
| `docs/01-cadrage.md` | Project charter, governance, scope |
| `docs/02-exigences.md` | Requirements, target values, validation methods |
| `docs/03-analyse-fonctionelle/` | Functional analysis and synoptic diagrams |
| `docs/04-architecture-systeme.md` | Hardware and software architecture |
| `docs/05-choix-techniques.md` | Trade-off studies and component selection |

## 3. Planning — Projects, Issues and Milestones

The project plan does not live in a file. It lives in the GitHub tools, so that it is visible to everyone and always up to date.

- **Milestones** — one per phase of the project. The phases are listed in the `README.md`, in the *Project Status* section. A milestone shows what the phase must deliver and when it is due.
- **Issues** — the individual tasks. Each one is assigned, labelled, and closed when it is done. An issue is the trace of a piece of work: who did it, and when.
- **Projects** — the board that shows the state of every task at a glance. The columns follow the life of a task: *Todo* → *In progress* → *Blocked* → *Done*.

**How the three work together:** the project board shows the tasks, each task is an issue, and each phase is a milestone. To take a task, move it to *In progress* in the board and assign yourself on the issue. To finish it, close the issue, and the board updates itself.

## 4. If you want to write in the repository

Two members of the team maintain this repository. Everyone else reads it, comments on it, and opens issues on it.

If you would like to write in the repository as well, say so — a maintainer can grant you write access, and the website is enough to make a contribution from there. Nothing is expected of you in terms of technical skill, and nobody will ask you to learn Git in order to take part in the project.

## 5. The one rule

**If something is decided in a meeting or in a messaging group, it must end up in the repository.** A decision, a task, a result, a piece of information.

The maintainers are responsible for writing it down. If something is still missing after two days, open an issue and point it out.

---

# Part 2 — For the repository maintainers

This part concerns the two people who write in the repository.

## 6. General Principles

<ul>
    <li>
        Keep contributions focused on a specific task or objective.
    </li>
    <li>
        Follow the existing repository structure.
    </li>
    <li>
        Document important technical decisions and justify them with evidence where possible.
    </li>
    <li>
        Do not commit generated binaries, temporary files, credentials, API keys, or other secrets.
    </li>
    <li>
        Discuss major architectural changes with the team before implementing them.
    </li>
    <li>
        Keep documentation consistent across subsystems.
    </li>
</ul>

## 7. Who writes what

| Who | Writes in the repository? | Tool used |
| :--- | :--- | :--- |
| **The 2 maintainers** | Yes | GitHub website, or Git command line |
| **Developers (firmware)** | Yes, for the code only | Git command line |
| **Everyone else** | No | GitHub website, from a browser or a phone |

**Why two maintainers, and not one?** Because a single maintainer becomes a blocking point: if that person is unavailable, the whole team is stuck. Two people who can both update the repository, and who both know the emergency procedures, remove that risk.

Write access is not a reward for seniority, it is a tool. It is granted to the people who actually need to write, and the two maintainers decide together who those are.

### Why the other members cannot simply edit a file

On a **public** repository, any member can click the pencil icon, edit a file, and propose the change. On a **private** repository, the situation is different:

- a member with read-only access sees the pencil icon, but **cannot save**;
- when they try, GitHub offers to **fork** the repository — the change would then live in a *copy* of the project under their own account, and the Pull Request would come from that copy, not from the original repository.

A fork of a private repository is a private copy that its owner is responsible for. The change looks like it was submitted, but it sits in the wrong place, and the team never sees it. This is why the Issues tab is the reporting channel (Part 1, Section 2).

## 8. Getting Started

Clone the repository:

```text
git clone git@github.com:quadricopter-project/quadcopter-UP-Pro.git
cd quadcopter-UP-Pro
```

Before starting new work, update your local "main" branch:

```text
git switch main
git pull origin main
```

If you prefer not to use the command line at all, you can edit any file directly from the website: open the file, click the pencil icon, make your change, and press the green "Commit changes" button. This requires write access — see Section 7.

## 9. The two ways to change a document

- **Direct edit** (a small update, a typo, your own notes):
  open the file on the website → pencil icon → edit → write a short message → **Commit changes**.
- **Pull Request** (a significant change, or anything that touches a shared document):
  pencil icon → edit → choose "Create a new branch" → **Propose changes** → **Create pull request** → the other maintainer reviews it → **Merge**.

Developers working on the firmware use the command line, with a branch per task.

## 10. Branching Strategy

The "main" branch contains the reviewed and integrated version of the project.

Create a separate branch for each task:

```text
git switch -c docs/requirements
```

Branch naming conventions:

<ul>
    <li>"docs/" — documentation changes</li>
    <li>"feat/" — new functionality or implementation</li>
    <li>"fix/" — bug fixes or corrections</li>
    <li>"refactor/" — restructuring without changing intended behavior</li>
    <li>"test/" — tests and validation procedures</li>
</ul>

Examples:

- "docs/functional-analysis"
- "docs/architecture-study"
- "feat/imu-driver"
- "test/motor-validation"

Avoid working directly on "main".

## 11. Commit Conventions

Use short, descriptive commit messages, preferably following Conventional Commits. For instance:

<ul>
    <li>"docs: add functional requirements"</li>
    <li>"feat: implement sensor data acquisition"</li>
    <li>"fix: correct timestamp validation"</li>
    <li>"test: add IMU validation procedure"</li>
    <li>"refactor: reorganize firmware modules"</li>
</ul>

Each commit should represent a coherent change.

**In plain words:** one commit = one clear change, and the message says *what* changed and *why*. Avoid messages like "update" alone. Write for the person who reads this in six months — probably you.

Commit often and small. Ten small commits are easier to review and easier to undo than one big commit made the night before the deadline.

## 12. Pull Requests

When your task is ready:

1. Review your changes locally.
2. Commit and push your branch.
3. Open a Pull Request targeting "main".
4. Explain what changed and why.
5. Link the relevant GitHub Issue using `Closes #<issue-number>` when appropriate. The issue then closes automatically when the PR is merged.
6. Request a review from the other maintainer — the second pair of eyes is the whole point of having two.
7. Address review comments before merging.

Do not merge changes that have unresolved critical issues or that contradict agreed technical decisions.

For documentation-only changes, verify Markdown formatting, links, terminology, and consistency with the project requirements.

**How to comment on a Pull Request:** comment on the content, not on the person. "This calculation does not include the battery mass" is much better than "you are wrong".

## 13. Collaboration and File Ownership

<ul>
    <li>
        Coordinate with the team before making substantial changes to a document another member is editing.
    </li>
    <li>
        Prefer separate files for independent tasks to minimize merge conflicts.
    </li>
    <li>
        Do not overwrite another contributor's work without discussion.
    </li>
    <li>
        When multiple subsystems are affected, communicate the impact in the relevant Issue or Pull Request.
    </li>
</ul>

Task assignments are tracked through GitHub Issues and GitHub Projects.

## 14. Technical Decisions

Important architectural or component-selection decisions should include:

<ul>
    <li>The problem being addressed</li>
    <li>The alternatives considered</li>
    <li>The evaluation criteria</li>
    <li>The selected option and its justification</li>
    <li>Known limitations, risks, and consequences.</li>
</ul>

Major decisions should be reviewed by the team and, when required, approved by the project supervisor before implementation.

A choice that is not justified is a choice that will be hard to defend at the final presentation. Write the decision down, so that it is not reopened in two weeks.

## 15. Safety and validation

Flight-related hardware and software must be validated progressively.

Document test procedures and results. Do not treat a successful compilation or simulation as proof that the flight system is safe.

Initial motor tests must be performed with propellers removed. Flight tests must follow an appropriate safety procedure and take place in a suitable environment.

If anything behaves unexpectedly, cut the thrust and write it down. Documented incidents are worth more than silent ones.

### Safety of our secrets (blocking rule)

**Never put a key, password, or token in this repository** — not in the code, not in the documents, not in a screenshot.

Everything you commit stays in the history, even if you delete it later. A key that was committed is a burnt key: revoke it immediately and create a new one.

Keep secrets in environment variables on your own machine (a `.env` file is already ignored by `.gitignore`) or in the team's password manager.

### Ownership and content

A commit carries your name permanently. Never commit:

- content taken from someone else without a licence or a citation;
- confidential information (supplier quotes, for example) without the supervisor's agreement;
- personal data belonging to other people (photos, private emails) without their permission.

## 16. Emergency procedures (maintainers)

Keep this short and practical. You should be able to do all of it without thinking.

| Situation | What to do |
| :--- | :--- |
| A file was deleted or corrupted | Open the file on GitHub → **History** → pick an old version → restore it |
| A bad commit reached `main` | `git revert <commit>` and push (never rewrite history on a shared branch) |
| A branch was pushed with mistakes | `git push --force-with-lease` on that branch only, and warn the other maintainer first |
| The other maintainer is unavailable | The work is not blocked: open an Issue, and use a direct edit for urgent corrections |
| A conflict appears in a Pull Request | Open the conflicting files on GitHub and use the **Resolve conflicts** helper, or ask the other maintainer |

**The rule that protects the project:** if you are not sure, do not force-push anything and do not rewrite history. Open an issue — it takes a minute and it is always cheaper than a lost day of work.
