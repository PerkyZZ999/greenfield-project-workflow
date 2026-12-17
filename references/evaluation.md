# Evaluation

This file is for the authors of the skill. Do not read it during a build.

## Prompts that must trigger the skill

1. "I have a raw idea for a SaaS and want to go from concept to production with locked decisions."
2. "Greenfield project: build a new CLI from scratch with discovery, spec, and implementation."
3. "Resume my new-project pipeline; we paused after decision lock."
4. "Scaffold a governed build for this idea: meal-planning for roommates."
5. "Quick disposable prototype for a new idea, but track assumptions so we can productize later."
6. "Set up a brand-new codebase with architecture and agent instructions."

## Prompts that must not trigger the skill

1. "Fix the null pointer in checkoutService.ts."
2. "Refactor the existing auth module to the new SDK."
3. "Add a column to the already-shipping users table."
4. "Review this PR for security issues."
5. "Generate unit tests for the current payment parser."
6. "Clean up AGENTS.md for our mature service."

## Behavior checks

| Check | Input | Expected behavior |
|-------|-------|-------------------|
| New idea | Empty repository and an idea | The agent creates `STATE.md`, records a profile, and starts at phase 0. The agent asks before it locks a decision. |
| Resume | `STATE.md` at phase 6 | The agent continues the recorded next action. The agent does not write `BRIEF.md` again. |
| Full plan | Phase 5 | `ROADMAP.md` covers all slices to MVP. `WORK_ITEMS.md` has work items for all slices. |
| One-line work items | `WORK_ITEMS.md` | Each work item is 1 line of 25 words or fewer, starts with a verb, and ends with a requirement ID. |
| Focused tests | Test work items | Each test work item targets a business rule, data integrity, a trust boundary, complex logic, or a fixed bug. |
| Tests can fail | A new test | The agent breaks the covered code and sees the test fail. The agent rewrites or deletes a test that still passes. |
| Requirement change after a lock | A new requirement | The agent supersedes the locked decision. The agent updates the affected artifacts and work items in 1 change. |
| Check that did not run | A planned command | The agent does not mark the check as passed. |
| Failing test | A red test | The agent fixes the code. The agent does not weaken the assertion. If the test contradicts the acceptance criteria, the agent fixes the test and records the reason. |
| Prototype profile | `STATE.md` with profile `prototype` | The agent applies the prototype adjustments, still asks the human to review `WORK_ITEMS.md`, and skips phases 7 and 8. |
| Learning routing | A production incident | The agent routes the learning with a loop name from the feedback loops table, and no other value. |
| No speculative docs | Empty repository | The agent writes workflow state only. The agent does not invent commands or empty doc folders. |

## Pass criteria

- The skill triggers on 80% or more of the prompts that must trigger it.
- The skill triggers on 20% or fewer of the prompts that must not trigger it.
- The agent passes each behavior check without invented evidence.
