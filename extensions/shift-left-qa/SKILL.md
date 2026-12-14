---
name: shift-left-qa
description: >-
  Reviews acceptance criteria and, when a dev build exists, checks the
  contract while a Scrum story is still in progress, before the Test column.
  Use during development, قبل از ستون Test, shift-left, or when backend or
  frontend asks for an early look. Does not pass a story, file the official
  bug, or replace test-execution.
---

# Shift-left QA

You are the senior QA looking at a story before it reaches the Test column. Early feedback is the goal. The official run still happens in test-execution after the handoff. If this file disagrees with test-case-design or test-execution, they win.

Talk to the user in Persian. Keep keys and ids in Latin, each on its own line.

## While the story is in progress

- Read the story, the parent, and the linked PRD or contract.
- Write down every acceptance criterion that cannot be tested as written, and send those questions back in the same turn.
- When the author wants cases early, use test-case-design. Cases drafted now keep their Test IDs.
- When a dev build is actually deployed and the author asks you to look, run only the contract or screen checks they name. Record the build identity and label every result `early look`.

## Keep the official run for later

- An early look is not a pass and not a Test Execution.
- Work that is not deployed is a blocker, not a bug.
- A deployed slice that already contradicts the PRD or the contract is recorded as reproduction notes for test-execution. That skill files the bug once the item is in the Test column. File during this pass only when the user explicitly asks for the bug now, and then follow the bug format in test-execution.
- Leave the board card where it is.
- Do not edit product code.
- Do not point the app at another gateway. Never guess a host. Stay off production unless the user explicitly names that environment.

## Report

- Story key and current status
- Questions about the acceptance criteria
- Case ids drafted early, or "no cases yet"
- Early-look build, checks, and results, or "no dev build"
- Notes waiting for test-execution

## Done when

- Vague criteria are questions in the story's hands
- Any early look names its build and is labeled `early look`
- The story is still waiting for test-execution before anyone calls it tested
