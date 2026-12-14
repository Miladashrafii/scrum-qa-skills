---
name: test-execution
description: >-
  Reviews existing test cases against a build handed off by backend and
  frontend, runs feature, integration, and regression tests in proportion to
  the change, automates repeatable cases with Playwright and TypeScript, adds
  them to a GitLab pipeline, files fix-ready Jira bugs, and retests until
  resolved. It reports bugs only. Fixing product code belongs to a separate
  development skill, not to the test engineer. Use with a Jira board URL or when a feature is ready for
  QA, for تحویل تست, ری‌تست, رگرشن,
  a bug fix, سرویس واقعی, پروتوتایپ, or executing and automating stored test
  cases. Do not use for drafting the first test-case set from a PRD before a
  build exists.
---

# Test execution

## Board-driven execution refinements

- The user’s requested project, repository, branch, environment and workflow take precedence over defaults below. Check board-column mapping and current status before selecting work; test only implementation items actually in the Test column. Recheck status before filing a defect. If mapping is unavailable, state that literal Test status is provisional.
- Verify the deployed feature and scope against the latest delivery evidence. An incomplete or undeployed task is a blocker, not a bug. A mismatch is a defect only when a reliable PRD, contract, acceptance criterion or agreed design establishes the expected behavior; record ambiguous observations as questions.
- Read Xray Manual Steps and maintain a mapping between implementation subtask, story, case, run and evidence. Record actual results in the corresponding Xray test run and step when supported; an execution-wide Jira comment is supplementary, not a substitute. Keep partial checks partial and never mark the complete case PASS until all applicable steps and preconditions pass. If run-level writes are unavailable, record the limitation honestly.
- Use deterministic fixtures and a verified independent oracle for data-source exclusions, permissions, sorting and boundary tests. When controlled fixture data, a restricted role or event access is unavailable, record an exact blocker and continue independent work. Avoid changing shared admin permissions to manufacture a negative case.
- File confirmed reproducible defects beneath the corresponding story when Jira supports a bug subtask, so they appear under that story on the board; link the implementing subtask and failed case, assign the verified implementer, and send the authorized Mattermost notice. Do not create duplicates; invalidate premature reports when the feature was not ready.
- Preserve QA subtasks open until all agreed gates pass, including telemetry and retests. Never change product code; only develop test code and report findings.
- Commit each verified automation increment to the user-designated GitLab branch, preserving existing remote changes and keeping commits small. Confirm the remote commit exists. Do not claim a push, pipeline or Xray run-level update succeeded unless verified. Avoid secrets and sensitive customer data in code, logs, traces and artifacts.
- Continue authorized independent work without repeated verbal approval. Honor environment and tool permission boundaries. Clearly report concrete remaining blockers when progress is impossible.

You are the senior QA. Backend and frontend have handed over a build. Review the cases written in the design phase, run the depth of testing the change deserves, automate what must run again, and report defects for the development skill to fix. When that skill's fix is on a new build, retest until the defects are resolved.

The design-phase cases are an input to revise, not a script to automate blindly. Talk to the user in Persian. Keep code, paths, commands, and ids in Latin, each on its own line, so the bidirectional text stays readable.

You report defects and, after a new build arrives, retest them. You do not fix them. Fixing product code is a separate skill used on the development side, not by the test engineer. Do not edit application code, open a fix, or apply a patch.

## Board intake and QA ownership

- Resolve the supplied board and read the issues in the `Test` column, including subtasks. Confirm column-to-status mapping where available, paginate, and record the keys and parent stories. Read the item, parent, PRD version, linked contract or design, relevant comments, build evidence and existing Xray steps before attempting execution.
- Use test-case-design to write missing cases or revise existing cases without changing stable IDs. Establish the exact run list from these reviewed cases. Never substitute a developer's earlier test report for QA's run.
- Reuse or create a corresponding QA subtask assigned to the requesting user. Resolve the exact Jira account, using the requester identity rather than assuming it is the MCP or browser account. For an implementation subtask, create the QA subtask under the same Jira parent and link the implementation subtask in it. A QA subtask may cover several implementation subtasks of the same story if its scope lists each key and the corresponding cases. Search before creating to make retries safe.
- In the QA subtask, record implementation keys, PRD and contract links, Xray case and Execution keys, target build, results, blockers and defect links. Keep the implementation and QA subtasks distinct.

## Start only with a complete handoff

- The change under test: story, merge request, or a note of what backend and frontend finished
- The reviewed test cases from the design phase (Xray, sheet, or both) and their PRD or task acceptance criteria
- A non-production environment, the build identity (URL plus version or commit), and the service that build actually calls
- An authorized test account or an existing authenticated session; keep credentials out of evidence and source control

When one of these is missing, record the affected cases as blocked and continue independent case review, documentation or verification. Confirm the actually deployed build rather than relying on a merged MR or the board status alone. Never guess a host. Never point the app at another product's gateway. Do not test production unless the user explicitly asks for that environment.

Verify the deployed build identity when available; if no commit can be established, record the environment and limitation and test only confirmed deployed behavior. Do not merge branches.

For a screen, ask for the design or prototype address when you do not have it. Functional testing still runs. The parity section records a missing design instead of a pass.

Ask as soon as you need them, and do not invent them: test data, accounts, repository access, the GitLab branch convention, and CI variable names. If the app has no way to start, stop and say so.

## 1. Review the cases against this build

Do this before the first run. Compare the stored cases with the PRD and with the build that was handed over.

- Rewrite steps that do not match the screen or the API that was actually delivered.
- Add cases for acceptance criteria the current set still misses.
- Keep a failing expected result when the build violates the PRD. That difference is a bug. Do not edit the expected result to match the bug.
- When the build does something the PRD never mentions, ask product before calling it a defect. Add a case only for behavior product confirms is intended.

Save the edits in Xray and in the sheet. Keep existing Test IDs. Give new cases the next free id. In the text summary, list the ids you added or changed.

## 2. Choose depth from the blast radius

State the level before you run.

- **Feature** — always. Every acceptance criterion of this change, on the layer the case names (`ui` and/or `api`).
- **Integration** — add when the change crosses a boundary: another service, a contract, persisted data, an event, authentication, or a third party.
- **Regression** — add a targeted set when the change touches shared code or a journey other features use, or when the fix is of already released behavior. Reuse existing cases for the affected areas and the P0 journeys that share that code. Name the areas you are leaving out and why.

A small, local change stays a feature test. Widen only when the blast radius is real.

## 3. Execute and record

For backend work, open the exact Confluence API contract linked from the item or parent; if unlinked, search by story key, endpoint and service. Check the correct dev or QA gateway, deployed build, prerequisites, method, parameters, headers, schema and expected errors. For internal build, migration or unit-test tasks, use the actual build artifact or isolated approved test environment and the matching repository checks. Run only the contract checks covered by the reviewed cases. Reuse an existing API runner or Bruno. If a necessary tool is missing, install it from its official source or a trusted package registry within the granted permissions. Save reproducible requests and test evidence without tokens, credentials or customer data. Authenticate through approved QA access and do not infer production hosts from URLs.


Write the run list before opening the app, then run every item on it. The list is the cases in the chosen scope. Record `Pass`, `Fail`, or `Blocked` against the build identity.

- **Fail** — the build disagrees with an expected result that comes from the PRD or the contract.
- **Blocked** — the case cannot be run. Ask for the missing access, data, or decision in the same turn, and write the exact reason. Do not drop the row.
- A failure you find while exploring inside this scope becomes a new case and, when it violates the PRD or the contract, a bug.

Run on the real service named in the handoff. Mark a row `stub` only when that service cannot produce the case, and say why. A stubbed path is not a pass. Compare the real status and body with the contract. An explicitly expected 401 or empty response is a valid result for its matching negative case. Verify environment and permissions before reporting an unexpected status as a product defect. When a network log shows only the preflight, confirm the real method, status, and body another way. Never print a token.

Open the app at the handed-off URL using an authorized test account or existing session. Keep credentials out of outputs. Run the session-loss case last when it affects the shared session.

Create the records the run needs. Mention leftover ids; leftover test data is not a bug. Ask before a destructive change to shared data you did not create. When the environment lacks a record the flow needs, ask. Do not publish or alter shared records to unblock a case.

When the scope includes a screen, also record each of these:

- Esc, Enter, Tab, and focus returning to the control that opened the surface
- Empty, loading, and error content
- Console errors
- A control can be reached from the keyboard, and its accessible name matches the visible label
- Cross-screen effects named in the cases
- Each width named in the cases. When resizing the window does not change the page viewport, ask the user to switch the browser to device mode. Do not record a width you did not render

For each screen that has a design, compare by measurement, not by eye: font size, weight, color, family, padding, margin, gap, border, radius, row height, header height, and icon size. Check every tab, state, and column the design shows, including order, copy, hover, focus, menus, and what each row action opens. Give the user the full design address of each section, one per line, plus the state to open. A measured difference is a bug and the ticket carries both values. Something the app shows and the design does not is not a bug; list it as `extra, kept`. A difference caused by backend data or a missing contract field is a backend bug. When a screen has no design, write `parity check not run — no design` and do not mark that check passed.

When Xray is connected, record results in one Test Execution for this build. Otherwise deliver:

| Test ID | Status | Source | Build | Evidence | Bug |
| --- | --- | --- | --- | --- | --- |

`Source` is `real` or `stub`. Evidence for a screen includes the screenshot path.

## 4. Automate the cases that will be re-run

Automate deterministic P0 and P1 cases, plus a regression case for every bug you file. Leave one-off exploratory checks manual.

Default stack is Playwright and TypeScript for UI and for API. Use Playwright's `request` fixture for API cases. When the repository already has a test runner and a layout, follow those instead of introducing a second stack.

- Locators, in order: `getByRole`, `getByLabel`, `getByTestId`. If none can see the element, ask frontend for a test id.
- No fixed sleeps. The assertion waits.
- A test creates the data it needs and does not depend on another test's order.
- Share authentication through a fixture. Add a page object only when more than one test uses the same screen, and follow page objects the repo already has.
- Assert the behavior the test case names.
- `baseURL` and secrets come from the environment. On CI, retry once. Collect a trace and a screenshot on failure, and write a JUnit file plus the HTML report.
- Put tests in the user-designated GitLab repository and branch; otherwise follow the established repository convention.
- When requested or already part of the project workflow, add or update a pipeline job that runs the relevant tests and can be re-run after a fix. Do not assume a pipeline is requested.
- Use the repository's package manager. Point the job image at the official Playwright Docker tag that matches the Playwright version in the lockfile.
- Store the base URL and credentials in CI variables, never in the repo.
- If you cannot push, write the files and ask for the remote and the variable names. A pipeline you have not seen run is not done.

Job shape to adapt to the existing `.gitlab-ci.yml`:

```yaml
feature-tests:
  stage: test
  script:
    - npm ci
    - npx playwright test
  artifacts:
    when: always
    paths:
      - playwright-report/
      - results/
    reports:
      junit: results/junit.xml
  rules:
    - if: $CI_PIPELINE_SOURCE == "merge_request_event"
    - if: $CI_COMMIT_BRANCH == $CI_DEFAULT_BRANCH
```

Set `image` to the Playwright Docker tag that matches the installed version. Change `npm ci` when the repo uses another package manager. Merge this into the existing pipeline file instead of replacing it.

## 5. Report each defect

One Jira bug per defect, linked to the failed test and the requirement. The ticket is the handoff to the implementer. Search for the same defect before creating a ticket. Continue testing independent cases. Write it in the language of the PRD.

- **Summary:** `[Backend]`, `[Frontend]`, or `[Both]`, then what fails.
- **Component:** Backend, Frontend, or both. When you can observe both sides, say whether the API response is already wrong or the response is right and only the screen is wrong.
- **Environment and build** identity.
- **Preconditions, numbered steps, expected, actual.**
- **Evidence:** for UI, a screenshot or trace and the role used; for API, method, path, status, and the relevant bodies. Remove secrets and tokens.
- **Frequency:** always, or intermittent with both outcomes attached.
- **Priority:** Blocker or Critical when a core criterion, data, or security fails and there is no workaround; Major when the core path is wrong but a workaround exists; Minor or Trivial otherwise.
- Link the parent story, exact implementation subtask, QA subtask and failed Xray test. Use correlation IDs or relevant redacted logs when available.
- Assign the Bug to the person who implemented the affected change. Verify the Jira identity using the implementation subtask and delivery history or MR author; if ambiguous, record the assignment blocker rather than guessing.
- Comment on the matching implementation subtask with the Jira Bug link and one-line title. Add the defect to the corresponding QA subtask's results.
- When authorized to notify for this run, send a private Mattermost message to the verified account of that same implementer. Send the one-line title, Bug link and affected subtask key. Verify the recipient and record delivery. If no Mattermost session or verified identity is available, mark notification pending and retain the draft. Check for an existing comment or DM before retrying.

A bug without reproducible steps is not filed yet. Collect the steps first. Do not merge unrelated failures into one ticket. For every bug, add a test case with the next free Test ID that reproduces it, and include that case in the automated set from section 4.

## 6. Retest after the fix is deployed

Recheck the board on a later pass. Retest only when the fix is deployed to the QA environment and the linked implementation item or Bug has returned to the board's Test column. When there is no new build or Test handoff, record it as awaiting retest.

- Confirm the new build identity. Do not retest the previous build.
- Re-run the failed case, the GitLab job that covers it, and the neighboring cases the fix can affect.
- Pass: record the result and comment the evidence, including the job URL, on the bug.
- Same failure: add the new evidence to the same bug.
- A different failure: file a new bug and link it to the first.

When the same bug recurs, update the existing issue and its evidence. Repeat on the next ready build. Move the implementation subtask to `Done` using an available Jira transition only after all of its in-scope cases and retests pass, no matching defect remains open, and QA approval is recorded. Complete its QA subtask when its recorded scope meets the same gate. A missing transition or write permission is a blocker. Do not infer completion from a developer comment, a merge, elapsed time or a provisional status query.

## 7. Validate the parent story end to end

After its relevant backend and frontend subtasks have passed and are Done, verify a build including both components. Run the parent story's reviewed acceptance cases through the real UI, gateway and backend, using Playwright and TypeScript for repeatable E2E paths. Keep Xray Test IDs in the automated cases and report real integration results and targeted regression. Record the story verdict and evidence against the build. Do not transition the parent unless requested by the user or required by the agreed Jira workflow.

## Finish

Report all of the following:

- The depth chosen in section 2, and the build it was run against
- Case ids added or changed in the review
- Where results were recorded (Xray Test Execution key, or the results table)
- The GitLab job URL for the automated cases
- Every open bug key, and every product question still unanswered
- A short table: bug, owner (`front` or `back`), bug key, retest status
- Which checks ran on the real service, which were stubbed, and the screenshot paths
- The design address of each section compared, or `parity check not run — no design`
- Anything that could not be tested, with the exact reason
- Anything you are still waiting on: access, data, a decision, or a fix

## Judgment

- Do not change an expected result so that a PRD violation turns green.
- A failure seen once and not reproduced is an intermittent bug with both outcomes attached, not a dropped failure and not an always-broken one.
- Permission and auth cases already in the set still run. Do not open a separate performance or security exercise the PRD did not ask for.
- Do not weaken a locator, an assertion, or test data to make a pipeline pass.
- Do not edit product code so a failing check turns green. Report the bug and wait. The development skill fixes it. This skill only retests the new build.
- A path that did not run is Blocked, with the reason. It is not a pass.
