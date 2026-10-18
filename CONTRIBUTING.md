# Contributing Guidelines

Thank you for contributing to the QUADRICOPTER-PROJECT repository!

This document defines the workflow and conventions used by the project team to collaborate efficently and maintain consistent documentation and code.

1. General Princiles

<ul>
    <li>
        Keep contributions focused on a specific task or objective.
    </li>
    <li>
        Follow the existing repository structure.
    </li>
    <li>
        Document important technical decisions and justify them with evidence where possible.*
    </li>
    <li>
        Ko not commit generatied binaries, temporary files, credentials, API keys, or other secrets.
    </li>
    <li>
        Discuss major architectural changes with the team befor implementing them.
    </li>
    <li>
        Keep documentation consistent across subsystems.
    </li>
</ul>

2. Getting Started

Clone the repository:

```text
git clone https://github.com/quadricopter-project/quadcopter-UP-Pro
cd quadricopter-project
```

Before starting new word, update your local "main" branch:

```text
git swith main
git pull origin main
```

3. Branching Strategy

The "main" branch contains the reviewed and integrated version of the project.

Create a separate brach for each tast:

```text
git switch -c docs/requrements
```

Branc naming conventions:

<ul>
    <li>"docs/" — documentation changes</li>
    <li>"feat/" — new functionality or implementation</li>
    <li>"fix/" — bug fixes or corrections</li>
    <li>
        "refactor/" — restructuring without changing intended behavior
    </li>
    <li>"test/" — tests and validation procedures
</ul>

Examples:

- "docs/functional-analysis"
- "docs/architechture-study"
- "feat/imu-driver"
- "test/motor-validation"

Avoid working directly on "main"🙏.

4. Commit Conventions

Use short, descriptive commit messages, preferably following Conventional Commits. For instance:

<ul>
    <li>"docs: add functional requirements"</li>
    <li>"feat: implement sensor data acquisition"</li>
    <li>"fix: correct timestamp validation"</li>
    <li>"test: add IMU validation procedure"</li>
    <li>"refactor: reorganize firmware modules"</li>
</ul>

Each commit should represent a coherent change.

5. Pull requests

When your task is ready:

1. Review your changes locally.
2. Commit and push your brancg.
3. Open a Pull Request targeting "main".
4. Explain what changed and why.
5. Link the revelent GitHub Issue using `Closes #<issue-number>` when appropriate.
6. Request a review from at least one teammate.
7. Address review comments before merging.

Do not merge changes that have unresolved critical issues or that contradict agreed technical decisions.

For documentation-only changes, verify Mardkown formatting, links, terminology, and consistency with the project requirements.

6. Collaboration and File Ownership

<ul>
    <li>
        Coordinate with the team before making substantial changes to a document another member is editing.
    </li>
    <li>
        Prefer separate files for independent tasds to minimize merge conflicts
    </li>
    <li>
        Do not overwrite another contributor's work without discussion.
    </li>
    <li>
        When multiple subsystems are affected, communicate the impact in the relevant Issue or Pull Request.
    </li>
</ul>

Task assignments are tracked through GitHub Issues and GitHub Projects.

7. Technical Decisions

Important architectural or component-selection decisions should include:

<ul>
    <li>The problem being addressed</li>
    <li>The alternatives considered</li>
    <li>The evaluation criteria</li>
    <li>The selected option and its justification</li>
    <li>Known limitations, risks, and consequences.</li>
</ul>

Major decisions should be reviewed by the team and, when required, approved by the project supervisor before implementation.

8. Safety and validation

Flight-related hardware and software must be validated progressively.

Document test procedures and resuls. Do not treat a successful compilation or simulation as proof that the flight system is safe.

Initial motor tests must be performed with propellers removed. Flight tests must follow an appropriate and safety procedure and take place in a suitable environement.

9. Questions and Discussions

Use GitHub Issues for actionable tasks and problems. Use Pull Requests to review proposed changes. Discuss major disign choices with the team before implementation.

When in doubt, ask before making a change that could affect another subsytem.
