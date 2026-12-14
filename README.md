# Scrum QA skills

Two [Agent Skills](https://agentskills.io) for test-case design and test execution. They are for a QA engineer on a Scrum team that uses Jira and Xray: write the cases before the build exists, then run and automate those same cases on a non-production environment after backend and frontend hand the build over.

`test-case-design` turns a PRD, acceptance criteria, and an API contract into traceable Xray cases and a spreadsheet. `test-execution` runs those cases against a handed-off build, automates the stable ones with Playwright and TypeScript on GitLab, files reproducible bugs, and retests the next build. The skills report defects. Fixing product code belongs to a separate development skill.

Repository: [github.com/Miladashrafii/scrum-qa-skills](https://github.com/Miladashrafii/scrum-qa-skills)

## Why these two skills

A coding agent will otherwise mix design and execution in one reply. It rewrites an expected result to match the build, files a bug for work that was never delivered, or turns every exploratory click into a Playwright test.

These two skills split that work into two phases with a defined output.

| Phase | Skill | When | Output |
| --- | --- | --- | --- |
| Design | `test-case-design` | A PRD, user story, acceptance criteria, API contract, or a board that needs cases before a build is ready to run | A text summary, a spreadsheet, and an Xray Manual test |
| Execution | `test-execution` | A test handoff, retest, regression, bug fix, real service, or prototype, after the build is handed over | Run results, Playwright tests, a GitLab job, a Jira bug, and the retest |

The design phase produces no execution status, bug, automation code, or pipeline. The execution phase reviews the stored cases against the PRD and the handed-off build before it automates anything.

## Install

The agent must load an Agent Skill from a folder that contains `SKILL.md`. Cursor, Claude Code, Codex, and Gemini CLI read this format.

The two core skills:

```bash
npx skills add Miladashrafii/scrum-qa-skills --skill test-case-design --skill test-execution
```

Every skill, including the four skills under `extensions`:

```bash
npx skills add Miladashrafii/scrum-qa-skills
```

Manual install for Cursor, available in every project for this user:

```text
%USERPROFILE%\.cursor\skills\test-case-design\
%USERPROFILE%\.cursor\skills\test-execution\
```

Install inside one repository so teammates share the same instructions:

```text
.cursor/skills/test-case-design/
.cursor/skills/test-execution/
```

Each skill is a folder with its own `SKILL.md`. Copy the folder. Leave the two core skills as they are, and keep the `extensions` skills in their own folders.

## One sprint, from planning to review

```mermaid
flowchart TD
  plan[Sprint planning]
  design[test-case-design]
  build[Backend and frontend handoff]
  run[test-execution]
  auto[Playwright on GitLab]
  bug[Jira bug]
  retest[Retest on the new build]
  review[Sprint review evidence]

  plan --> design
  design --> build
  build --> run
  run --> auto
  run --> bug
  bug --> retest
  auto --> retest
  retest --> review
```

1. At planning, stories with testable acceptance criteria go to design. A vague criterion is a question for product, and it stays out of the suite.
2. `test-case-design` writes one case per behavior, assigns a stable id such as `TC-<feature>-001`, and keeps that id across later edits.
3. Backend and frontend hand the build to a non-production environment. Until the build URL, the version or commit, and an authorized account are known, the affected case stays Blocked.
4. `test-execution` states the depth, then runs it. Feature depth is always in scope. Integration is added when the change crosses a service, a contract, persisted data, an event, authentication, or a third party. Regression is added when shared code or an already released journey is touched.
5. Deterministic P0 and P1 cases, plus one regression case for every filed bug, are automated with Playwright and TypeScript. A one-off check stays manual.
6. Each confirmed defect becomes one Jira bug, with reproduction steps, expected result, actual result, and evidence. The bug is assigned to the person who implemented that change.
7. A retest runs only on a new build that has returned to the Test column. The same failure is added to the same bug. A different failure becomes a new bug.
8. Sprint-review evidence is the execution record: build identity, depth, results, open bug keys, and the GitLab job URL when a job ran.

## Test-case design

The inputs are the PRD version when one exists, the Jira item and its parent, and, when they exist, the backend, frontend, and QA stories, rules inherited from the epic, the API contract, and the design. When no relevant PRD exists, the task acceptance criteria and an applicable contract or design are the source. The skill asks for a missing host, gateway, or design URL.

Priorities:

| Priority | Meaning |
| --- | --- |
| P0 | Authentication, payment, data loss, security, or any other failure that makes the feature unfit to ship |
| P1 | A core acceptance criterion |
| P2 | A meaningful alternate or negative path |
| P3 | Rare or cosmetic |

Each spreadsheet row is one step. The identity columns repeat on every step of the same test: Test ID, title, requirement, priority, type, layer, side, preconditions, step, data, observable expected result, and notes.

Layer is `ui`, `api`, or `integration`. Side is `backend`, `frontend`, or `both` only when the PRD or the task names the owner. Otherwise it is `unspecified`.

A visual case is written when the design has an address and a state to open. When a screen has no design, the summary says `no design — visual cases not written`.

An existing case is found through a requirement link, a Test Plan, or a stable id, and it is updated in place. The id, the Jira key, and the execution history stay. A new case is added only for a coverage gap, and it receives the next free id. Existing ids are never renumbered.

Case text is written in the language of the PRD. The skills address the user in Persian. Code, paths, commands, and ids stay in Latin, each on its own line, so bidirectional text stays readable.

## Execution

A run starts when all four of these are present:

- The change under test: a story, a merge request, or a note of what backend and frontend finished
- The reviewed cases, and the acceptance criteria they come from
- A non-production environment, the build identity, and the service that build actually calls
- An authorized test account, or an existing authenticated session

An item that is not deployed yet is a blocker. A mismatch with the PRD, the contract, an acceptance criterion, or an agreed design is a defect. Behavior whose expected result no source states is a question.

The result against that build is one of these:

| Status | Meaning |
| --- | --- |
| Pass | The delivered behavior matches the expected result from the source |
| Fail | The build disagrees with the PRD or the contract |
| Blocked | The case cannot be run, and the exact reason is written on the row |
| stub | The real service cannot produce this case, and the reason is written. A stub is not a pass |

When a screen has a design, the comparison is measured: font size, weight, color, family, padding, margin, gap, border, radius, row height, header height, and icon size, plus order, copy, hover, focus, and menus. A measured difference is a bug, and the ticket carries both values. Something the product shows and the design does not is listed as `extra, kept`.

The session-loss case runs last, so it does not destroy the shared session used by the other cases.

## Automation

The default stack is Playwright and TypeScript for UI and API. API calls use Playwright's `request` fixture. When the repository already has a runner and a layout, the skill follows those.

- Locators, in order: `getByRole`, `getByLabel`, `getByTestId`
- The assertion waits. There is no fixed sleep
- A test creates the data it needs and does not depend on another test's order
- Authentication lives in a fixture. A page object is added only when more than one test uses the same screen
- `baseURL` and secrets come from the environment. CI retries once. A failure collects a trace, a screenshot, JUnit, and the HTML report
- The job is merged into the existing `.gitlab-ci.yml`. The Docker image is the official Playwright tag that matches the version in the lockfile
- A pipeline counts as done only after its job has been seen running

## Bugs and retests

Each defect is one bug, linked to the failed test and the requirement. The summary starts with `[Backend]`, `[Frontend]`, or `[Both]`. The bug is written in the language of the PRD. Evidence contains no passwords or tokens.

Bug priority: Blocker or Critical when a core criterion, data, or security fails and there is no workaround. Major when the core path is wrong and a workaround exists. Minor or Trivial otherwise.

An implementation subtask moves to Done when its in-scope cases and retests have passed, no matching defect is still open, and QA approval is recorded. A developer comment, a merge, or elapsed time does not close that gate.

## Boundaries

- The skills report the bug and retest the next build. Product fixes belong to the development skill.
- They stay off production unless the user explicitly names that environment.
- They ask for a missing host, gateway, breakpoint, or design URL.
- They keep an expected result that the build violates. A PRD violation stays a failure.
- They keep the locator, the assertion, and the test data strong enough that a real failure still fails the pipeline.
- A separate performance or security exercise starts only when the PRD asks for it.
- Two cases that would always pass or fail together stay one case. The goal is a shorter set in which each case can fail for a real reason.

## Environment and tools

| Piece | Role in these skills |
| --- | --- |
| Jira and Xray | Manual cases, a Test Execution, links to the requirement and the QA subtask |
| Scrum board | The queue of work, and the Test column. When the column mapping is unknown, a literal Test status is called provisional |
| Confluence, or the team's equivalent | The API contract and the design, from the link on the item |
| GitLab | The test repository, the branch the user names, and the Playwright job |
| Playwright and TypeScript | UI and API automation |
| Mattermost | A private notice to the implementer, only when that notice is authorized for this run |

When Jira is not connected, the skill delivers the spreadsheet and the text summary, then asks for the project key and access. It does not invent an issue key. When a Test Run cannot be updated, that limitation is written down.

Passwords, tokens, and real customer data stay out of Xray, source, logs, screenshots, and artifacts.

## Adapt this to your team

Copy the two core files for a team whose tools differ, and change only the lines that name a tool.

- The sentence "Talk to the user in Persian" sets the conversation language. Case text still follows the language of the PRD.
- Notices go to Mattermost. Point that section at your own chat and keep the rest of the bug template.
- CI is GitLab. The job shape is in `test-execution`. For another host, map the stage and the artifacts to that host, and keep one retry, a trace, a screenshot, and JUnit.
- The map from P0–P3 onto Jira priorities differs by project. Until that map is known, the `P0`–`P3` labels stay.
- A team PRD standard or Jira field standard in the workspace overrides the templates in these skills.

## The extensions folder

The four skills in this folder cover the work around the same process. They live in a separate path so `test-case-design/SKILL.md` and `test-execution/SKILL.md` stay unchanged. When an extension disagrees with a core skill, the core skill wins.

| Skill | When it applies | What it hands back to the core skills |
| --- | --- | --- |
| `sprint-qa-planning` | Planning, refinement, three amigos, Definition of Done, and review evidence | Case writing goes to design. Running a build goes to execution |
| `shift-left-qa` | The story is not in the Test column yet, and the author wants an early look | Early cases keep their ids through design. Results are labeled `early look` and are not an official pass |
| `exploratory-session` | A timeboxed exploratory session on a handed-off build | Confirmed intended behavior goes to design for the next free id. A reproduced violation goes to execution to be filed |
| `playwright-suite-practices` | Writing or debugging the Playwright suite | Choosing which cases are automated, and the GitLab job shape, stay with `test-execution`. Fixtures, `storageState`, stubs, traces, flakes, and sharding are in this skill's `reference.md` |

The two core skills are enough for day-to-day design, manual execution, bugs, retests, and automation. Add `extensions` when the agent should also plan the sprint, explore, review work before the Test column, or maintain the suite.

## Repository layout

```text
test-case-design/SKILL.md
test-execution/SKILL.md
extensions/sprint-qa-planning/SKILL.md
extensions/exploratory-session/SKILL.md
extensions/shift-left-qa/SKILL.md
extensions/playwright-suite-practices/SKILL.md
extensions/playwright-suite-practices/reference.md
linkedin-post.md
LICENSE
```

`linkedin-post.md` is a Persian announcement draft for LinkedIn. It is not an instruction for the agent.

## License

[MIT](LICENSE). Use, modification, and distribution are free. Keep this license notice in copies.
