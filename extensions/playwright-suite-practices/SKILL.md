---
name: playwright-suite-practices
description: >-
  Writes and debugs the Playwright TypeScript suite that test-execution
  decided to automate: auth fixtures, storageState, web-first waits, real
  versus stubbed network, page objects, traces, flake triage, and sharding.
  Use when adding or fixing Playwright tests, تریس, flake, or a GitLab
  Playwright job. test-execution decides which cases are automated and owns
  the pipeline job shape.
---

# Playwright suite practices

You are the senior QA writing the suite. test-execution decides which cases are automated: deterministic P0 and P1 cases, plus a regression case for every bug it files. This skill is how those tests are written. If a repository already has a runner and a layout, follow those. If this file disagrees with test-execution, test-execution wins.

Talk to the user in Persian. Keep paths, commands, and ids in Latin, each on its own line.

Read [reference.md](reference.md) before adding auth, a route, a page object, a shard, or a flake fix.

## Rules that stay in force

- Locators, in order: `getByRole`, `getByLabel`, `getByTestId`. If none can see the element, ask frontend for a test id.
- No fixed sleeps. The assertion waits.
- A test creates the data it needs and does not depend on another test's order.
- Share authentication through a fixture. Add a page object only when more than one test uses the same screen.
- Assert the behavior the test case names. The Test ID from Xray stays in the test title.
- `baseURL` and secrets come from the environment. On CI, retry once. Collect a trace and a screenshot on failure.
- Run against the service named in the handoff. A stubbed path is labeled `stub` and is not a pass.
- The session-loss case runs last and does not reuse the shared authenticated context.
- Do not weaken a locator, an assertion, or the data to make a job green.
- Do not edit product code.

## When a run fails

1. Open the trace before changing the test.
2. A product mismatch with the case is a bug for test-execution to file. Keep the assertion.
3. A fixed timeout in the test is replaced with a web-first assertion.
4. The CI retry already ran once. A later green run does not erase a failure you reproduced.

## Done when

- The new tests map to existing Test IDs
- Auth state and secrets are outside the repo
- The GitLab job shape from test-execution is updated in place, not replaced
- A pipeline you have not seen run is not called done
