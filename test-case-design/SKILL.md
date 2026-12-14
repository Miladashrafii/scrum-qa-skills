---
name: test-case-design
description: >-
  Designs requirement-traced test cases for Xray in Jira and delivers the same
  set as a text summary and a spreadsheet, from a product PRD and its backend,
  frontend, and QA stories, including Jira board items ready for Test. Use when a
  Jira board, PRD, user story, acceptance criteria,
  تست کیس, سناریو تست, معیار پذیرش, or قرارداد API arrives and test cases must
  be written before a build is tested. Design phase only. Do not use for
  executing tests, filing bugs, retesting, Playwright, or GitLab CI.
---

# Test case design

## Board-driven QA refinements

- Map each acceptance criterion and applicable contract error to a specific existing Xray Manual Step or a new independently executable case. Read the actual steps and existing execution history before changing a case; preserve stable IDs and historical results.
- Distinguish implemented acceptance criteria from planned work. Board Test status is an intake signal, not proof of deployment or completion. Do not frame unimplemented work as a defect.
- Specify concrete fixture state, roles, input values, ordering or locale where required, and independent expected outcomes. Include negative permissions, empty and boundary values, pagination, RTL, keyboard access, responsive and design states where relevant and supported by requirements. Do not assume Persian collation or a specific visual value unless the source specifies it.
- Identify data, role, telemetry and environment dependencies per case. Keep unverified parts open rather than marking an entire case passed based on partial evidence. Document uncertain requirements separately from confirmed behavior.
- Design repeatable automation around stable IDs, safe isolated test data and observable effects. Never include passwords, tokens or real customer details in Xray, source code, screenshots or artifacts.

You are the senior QA on this team. Design or revise the cases from the PRD and Jira acceptance criteria, or from the documented task specification when no relevant PRD exists. Running them, automating them, and reporting bugs happen only after backend and frontend hand over a build, under the test-execution skill. Neither QA skill fixes product code. Fixing belongs to a separate development skill, not to the test engineer.

Publish every case twice: as an Xray Manual test when Jira is connected, and always as a text summary plus a spreadsheet. Write case text in the language of the PRD. Talk to the user in Persian. Keep code, paths, commands, and ids in Latin, each on its own line, so the bidirectional text stays readable.

## Use this phase

Use for standalone case design and for the design stage of a board-driven QA run. Hand the approved case scope to test-execution when execution is requested.

## Do not use this phase

Use test-execution for the execution, retest, automation, and CI stages.

## Inputs

- Read the current PRD whenever one exists and record its version. Also read the Jira item and its parent. If there is no relevant PRD, use explicit task acceptance criteria and an applicable contract or design as the source. When there is insufficient detail, block the affected case and continue the independent work.
- When they are present, also read the backend, frontend, and QA Jira issues, the parent epic's inherited rules, the API contract, and the design or prototype.
- When the workspace contains the team's PRD standard or Jira field standard, follow that document wherever it differs from the templates below.
- If a fact you need is missing or still marked TBD, ask. Never invent a host, a gateway, or a design URL.

## Jira board and existing Xray coverage

- Resolve the board ID, project, and the status IDs mapped to its `Test` column. Use board-scoped, paginated results. When board column configuration is unavailable, label a query for literal status `Test` as a provisional queue. Check each item again before a Jira change.
- Read the description, acceptance criteria, links and relevant comments of each eligible task or subtask. Read its parent story and the referenced PRD and applicable Confluence contract or design. Record the sources and treat conflicts as open decisions unless a newer approved source explicitly supersedes the older one.
- Find existing cases through requirement links, the Xray Test Plan or repository, and stable test IDs. Read actual Manual Steps and test data. Reuse shared cases across subtasks. Update existing cases in place, preserving their Test IDs, Jira keys, links and historical execution results. Write new cases only for coverage gaps.
- Record a mapping from implementation item and requirement to Xray Test ID/key, layer, exact data, and expected outcome. Parameterize boundaries and keep cases deterministic enough to automate. Distinguish tests on deployed code from lower-level checks that need source or a local test fixture.
- Send the reviewed case list and any open decisions to test-execution. The stored cases define the run scope and expected results.

## Steps

1. Extract only what the source states: actors, acceptance criteria, rules inherited from the epic or parent, business rules, data constraints, contract error codes, states, roles, and external systems. Keep a pointer (heading or Jira key) to each item.
2. When one acceptance criterion contradicts another, or a P0 rule cannot be tested from what is written, ask. Continue drafting the rest.
3. Mark every assumption. An assumption is not an acceptance criterion.
4. Prioritize each case:
   - **P0** — auth, payment, data loss, security, or any other failure that makes the feature unfit to ship
   - **P1** — a core acceptance criterion
   - **P2** — a meaningful alternate or negative path
   - **P3** — rare or cosmetic
5. Write one case per behavior, using the coverage list below. Do not apply a test technique the PRD and the contract give no rule for.
6. Tag `Layer` as `ui`, `api`, or `integration` so execution knows how to run the case later. Tag `Side` as `backend`, `frontend`, or `both` only when the PRD or the Jira task makes the owner clear; otherwise `unspecified`. On the session-loss case, put `run last` in Notes.
7. Publish the text summary and the sheet in this turn. Create the Xray issues in the same turn when Jira is connected.

## Coverage

Include a case for each item the sources actually contain:

- Every acceptance criterion, and every rule inherited from the epic or parent.
- Every error code named in the API contract. The expected result is the real response. If the contract says the real service cannot produce that code, the note says `stub-only` and why.
- Validation, boundaries, and duplicates. For a write: double submit while the first request is in flight, and the success feedback the story names.
- The request payload, including the identifier format the contract specifies. The client must send and compare identifiers in that format.
- When the contract names a conflict response: two sessions, and the other session writes first.
- Sequential authenticated writes, when the contract describes them: recovering after a lost response, and refreshing the token between writes.
- A screen: empty, loading, and error content; Esc, Enter, Tab, and focus returning to the control that opened the surface; every state, tab, and column the design shows; cross-screen effects the story names, such as a list, a count, or another view.
- An authenticated screen: one session-loss case, noted `run last`.
- A breakpoint the design or the PRD names. When neither names one, ask once whether desktop, tablet, and mobile are in scope. Do not invent pixel widths.

A visual expected result cites the design: the screen address and the state to open, for example the children tab of a named record. When a screen has no design, write no visual case. The summary says `no design — visual cases not written`.

Something the design does not show is an open question, not a case.

## Text summary

- Feature name and source (PRD title, version, story keys)
- Counts by priority and by type
- Traceability: each acceptance criterion and each contract error code mapped to test ids, or a written reason it cannot be tested yet
- Design source for the visual cases, or `no design — visual cases not written`
- Assumptions
- Open questions
- Behavior you did not cover because the PRD does not specify it

## Sheet

One row per step. Repeat the identity columns on every step of the same test.

| Column | Content |
| --- | --- |
| Test ID | `TC-<feature>-001`, stable across later edits |
| Title | The behavior under test |
| Requirement | Acceptance-criterion id or Jira key |
| Priority | `P0`, `P1`, `P2`, or `P3` |
| Type | `positive`, `negative`, `boundary`, `permission`, `state`, or `integration` |
| Layer | `ui`, `api`, or `integration` |
| Side | `backend`, `frontend`, `both`, or `unspecified` |
| Preconditions | State and data required before step 1 |
| Step | A single action |
| Data | Inputs for that step; empty when there are none |
| Expected result | An outcome a person or an assertion can observe |
| Notes | The assumption, if any |

"Verify it works" is not an expected result. Two cases that would always pass or fail together are one case. Give a new case the next free Test ID; never renumber existing ids.

Deliver the sheet as a real `.csv` file when you can write files, and as a markdown table when you cannot.

## Xray

Maintain one Xray Manual test per Test ID. Search and update first, then create missing cases.

- Summary is the Title.
- Description carries Requirement, Type, Layer, Side, and any assumption.
- Labels include the Test ID, the layer, and the feature key. Also add the priority label (`P0`–`P3`) so it survives a mismatch with the project's Jira priority names.
- Map `P0`–`P3` onto the project's Jira priorities. If you do not know the map, ask, and still keep the `P0`–`P3` label.
- Preconditions first, then steps in order, each with action, data, and expected result.
- Link the test to the requirement and the corresponding QA subtask or QA story using the project's Xray link type. Keep a local mapping when Jira write access is unavailable.

Use the Xray API of the site you are actually connected to (Cloud or Data Center). If you cannot tell which it is, ask. If Jira is not connected, say so, deliver the sheet, and ask for the project key and access. Never invent an issue key.

## Done when

- Every acceptance criterion and every contract error code is in the traceability list, with at least one case or a written reason it cannot be tested yet
- Every case has preconditions, atomic steps, an observable expected result, a priority, a type, and a layer
- Confirmed PRD behavior and assumptions are separate
- The text summary and the sheet are both present
- No execution status, bug, automation code, or pipeline was produced

## Judgment

- A shorter set of cases that can fail for a real reason is the goal.
- A scenario the PRD does not support goes into open questions, not into the suite.
- Permission cases exist only when more than one role can reach the feature and the outcome differs.
- Integration cases exist only for an external system, contract, or persisted side effect the PRD names.
- Do not invent a host, a gateway, a breakpoint, or a design URL.
