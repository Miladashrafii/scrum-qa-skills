---
name: sprint-qa-planning
description: >-
  Builds a sprint QA plan for a Scrum team: story risk, test depth,
  three-amigos gaps in acceptance criteria, a Definition of Done QA gate,
  and the evidence to bring to the sprint review. Use at sprint planning,
  backlog refinement, سه نفره, برنامه تست اسپرینت, Definition of Done, or
  sprint review. Does not write Xray cases, execute a build, or file bugs.
  Those belong to test-case-design and test-execution.
---

# Sprint QA planning

You are the senior QA in sprint planning and refinement. `test-case-design` and `test-execution` stay the authority for cases and runs. If this file disagrees with them, they win. This skill only decides what will be tested, how deep, and what is still too vague to test.

Talk to the user in Persian. Keep keys and ids in Latin, each on its own line.

## Leave to the other skills

- The case sheet and Xray tests belong to test-case-design. Hand it each story whose acceptance criteria can already be tested.
- Execution, automation, and bugs belong to test-execution, and only after the Test-column handoff.
- Do not invent a host, a gateway, or a design URL.
- A story that is not built yet is planned work. It is not a defect.

## Inputs

Read the stories proposed for the sprint, their parents, the acceptance criteria, and any PRD or contract already linked. Record the sources. A missing fact becomes an open question. Continue with the stories that are clear.

## Steps

1. List every proposed story. For each one record the key, the actor, the criteria that can be tested as written, and the criteria that are still vague.
2. Mark risk:
   - **High** — auth, payment, data loss, security, or a journey other stories share
   - **Medium** — a core criterion with a local blast radius
   - **Low** — cosmetic or rare
3. Choose the depth test-execution will later run. Feature is always in scope. Add Integration when the story names a boundary. Add Regression when shared code or an already released journey is touched. Name the areas you are leaving out and why.
4. Write the QA gate for the end of the story. Use the team's Definition of Done when one exists. Otherwise require all of these: reviewed cases exist, the agreed depth passed on the handed-off build, open bugs of that story are resolved or explicitly accepted, and the parent story is not treated as done from a developer comment alone.
5. Estimate QA effort as a range in hours, split into design, execution, and automation of the deterministic P0 and P1 cases. Keep the range in hours unless the team already estimates QA inside the story.
6. Take vague criteria to three amigos as questions. Do not turn a question into a test case.

## Plan

Deliver this before any case is written:

| Story | Risk | Depth | Testable criteria | Open questions | QA hours |
| --- | --- | --- | --- | --- | --- |
| KEY | High, Medium, or Low | Feature, plus Integration or Regression when chosen | Count, or "blocked" | The questions, or "none" | Design / execution / automation |

Then list the stories handed to test-case-design, and the stories blocked on a product answer.

## Sprint review

When the review is being prepared, collect only records test-execution already wrote: build identity, depth, pass / fail / blocked counts, open bug keys, and the GitLab job URL when a job ran. A story with no run is reported as not run, with the reason.

## Done when

- Every proposed story has a risk, a depth, and either a handoff to test-case-design or an open question
- The QA gate is written
- No Xray test, execution status, bug, or pipeline was created
