# Decisions and feedback loops

## Decision status

Each decision in `DECISIONS.md` has 1 status:

| Status | Meaning |
|--------|---------|
| `assumption` | Cheap to reverse; the agent can change it |
| `proposed` | Waits for approval by the human |
| `locked` | Binding until a replacement is locked |
| `superseded` | Replaced; kept as history |
| `rejected` | Declined; the rationale is kept |

Lock a decision when a wrong choice is expensive to reverse. Examples: authentication model, data store, tenancy, public API shape, production deploy target, handling of regulated data, structural frameworks.

Record cheap-to-reverse choices as `assumption`. Examples: lint rules, small libraries, file layout. Do not lock small choices.

Each decision record has these fields: ID, title, status, decision, rationale, alternatives, consequences, reopen criteria, approver, and date. If the rationale must last for the life of the project, write an ADR and link it.

## Change-impact loop

Run this loop when a locked decision is in doubt. Triggers: new evidence, a failure, a production learning, or a question from the human.

1. Name the IDs of the affected decisions.
2. Record the new evidence in `VALIDATION.md` or `LEARNINGS.md`.
3. Keep the old decision `locked`.
4. Write the replacement decision with status `proposed`.
5. List the affected artifacts: requirements, architecture, code, data, docs, `AGENTS.md`, tests, work items.
6. If the change affects stored data, include the migration and the rollback.
7. Recommend 1 option to the human and list the tradeoffs.
8. If the human approves, set the old decision to `superseded` and the new decision to `locked`.
9. Link both decisions to each other.
10. Update all affected artifacts and add work items in 1 change. Do not change unrelated decisions.

## Feedback loops

Select the loop from the symptom. The Production loop only routes a signal; every other loop name is a route value. `STATE.md`, `VALIDATION.md`, and `LEARNINGS.md` use these names, in lowercase, and no others.

| Symptom | Loop | Action |
|---------|------|--------|
| A test, lint, build, or review fails | Check | Fix the code in the current slice. If the same fix fails twice, change the hypothesis or ask the human. |
| A slice misses its acceptance criteria, and the criteria are clear | Slice | Add work items. If the design is wrong, go back to phase 5. |
| The acceptance criteria are ambiguous, or the scope conflicts | Product | Make the smallest change to `REQUIREMENTS.md`. If the scope changes, get approval from the human. Update the affected slices and work items. |
| A locked decision blocks a better path | Decision | Run the change-impact loop. |
| A release step, configuration, monitoring, or rollback is missing or wrong | Release | Go back to phase 7. Add the missing item to the `RELEASE.md` checklist and add work items. |
| An incident, a missed metric, or feedback from end users | Production | Stabilize the service first. Record the signal in `LEARNINGS.md`. Route the signal to 1 of the loops above. |

Before you change phase, record the loop trigger in `STATE.md` or `VALIDATION.md`.

WARNING: A waiver on a security, privacy, or data-integrity failure exposes data or end users. Do not waive these failures to keep a schedule.

Any other waiver names an owner, the risk, and a review date.
