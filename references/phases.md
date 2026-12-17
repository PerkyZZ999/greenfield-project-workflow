# Phase procedures

Each phase has a procedure and a gate. At the end of each turn, update `STATE.md`. Record each gate result in `VALIDATION.md`.

## Phase 0: Intake

1. Find the existing docs, `AGENTS.md`, `.cursor/rules/`, and workflow artifacts.
2. If `STATE.md` exists, read `STATE.md`.
3. Compare `STATE.md` with the repository. Set the phase from the evidence.
4. If `STATE.md` does not exist, create the artifact root and `STATE.md` only. The artifact root is `project/` inside the existing docs folder, or `docs/project/`.
5. Select the profile: `prototype`, `product`, or `high-risk`. Apply its [adjustments](#profile-adjustments) in every later phase.
6. Ask the human only about unknowns that change scope, constraints, or authority.

**Gate:** `STATE.md` records the profile, goal, phase, and next action.

## Phase 1: Idea

1. Write the problem, end users, and current alternatives in `BRIEF.md`.
2. Write the outcome and an observable success signal.
3. Write 2 or more non-goals.
4. Mark each guess as an assumption.

**Gate:** the human approves the brief.

## Phase 2: Discovery

1. List the constraints: technology, time, budget, legal, and integrations.
2. List the top 5 risks. Give each risk a mitigation or an explicit acceptance.
3. Include security, privacy, and data lifecycle risks. Match the depth to the profile; see [the profile adjustments](#profile-adjustments).
4. If a risk can stop the project and a test is cheap, write a spike.
5. Record the result: go, go with conditions, or no-go.

**Gate:** each show-stopper has a mitigation or an acceptance by the human. Each claim that drives a decision has a source or an assumption label.

## Phase 3: Spec

1. Write each requirement in `REQUIREMENTS.md` with testable acceptance criteria.
2. Separate the MVP requirements from later requirements.
3. Copy the non-goals from `BRIEF.md` and add new ones. From this phase on, `REQUIREMENTS.md` is the source of truth for non-goals; do not edit them in `BRIEF.md`.
4. Add the non-functional requirements that matter: security, performance, accessibility.

**Gate:** each MVP requirement is testable. The human approves the MVP boundary.

## Phase 4: Decision lock

1. List the consequential decisions: data store, authentication, deploy target, structural frameworks, public API shape.
2. Record each decision in `DECISIONS.md` with status `proposed`.
3. Give 1 default and the rejected alternatives for each decision.
4. Ask the human to approve.
5. Set each approved decision to `locked` and add reopen criteria.
6. Record cheap-to-reverse decisions as `assumption`.

**Gate:** each locked decision has a rationale and reopen criteria. No open decision blocks the architecture.

## Phase 5: Plan

1. Write `ARCHITECTURE.md`: components, data flow, trust boundaries, failure modes, test strategy.
2. Write all slices into `ROADMAP.md`, from the first slice to MVP complete.
3. Give each slice a user-visible outcome and acceptance criteria.
4. Write all work items for all slices into `WORK_ITEMS.md`. Include the test work items.
5. Follow [the work item rules](work-items-and-testing.md).
6. Verify that each MVP requirement maps to a slice.
7. Verify that each slice has work items.
8. Give the roadmap and the work items to the human for review.

**Gate:** the human reviewed the full roadmap and all work items. The first slice has no blocker.

## Phase 6: Implement

1. Do the work items of 1 slice at a time, in list order.
2. Before you edit, read the related code, docs, and tests.
3. Write the tests that the test work items specify.
4. After each change, run the smallest related check.
5. Check off each work item when its check passes.
6. At the end of the slice, run all checks.
7. When real commands and structure exist, update `AGENTS.md` and the README. Run each command that you document.
8. If you find new work, add a work item under the correct slice. Do not do work that has no work item.
9. If a locked decision blocks the work, run the change-impact loop. Do not work around the locked decision.

**Gate for each slice:** the slice meets its acceptance criteria. All checks ran and passed. The docs match the code. `WORK_ITEMS.md` and `STATE.md` are current.

## Phase 7: Release

1. Complete the `RELEASE.md` checklist: build, tests, migrations, configuration, secrets, monitoring, rollback.
2. Compare the README, `AGENTS.md`, and docs with the released code.
3. Run each documented command that is safe to run.
4. List each command that you did not run.
5. If the release changes persistent data, verify the migration and the rollback.
6. Ask the human to approve the release.
7. Record the version, date, and target.

**Gate:** the checklist is complete. `RELEASE.md` records the approval of the human.

## Phase 8: Observe

1. Record each signal in `LEARNINGS.md` with a severity: errors, adoption, feedback.
2. Route each learning to a loop with the table below. The loops are defined in [the feedback loops](decisions-and-loops.md#feedback-loops).
3. Add work items or start the change-impact loop for each routed learning.
4. Write the next action in `STATE.md`.

| Learning | Loop | Phase to resume |
|----------|------|-----------------|
| Bug | Check | Phase 6: Implement |
| A shipped slice misses its acceptance criteria | Slice | Phase 6, or phase 5 if the design is wrong |
| Gap in the spec | Product | Phase 3: Spec |
| Wrong decision | Decision | Phase 4: Decision lock |
| Operational gap | Release | Phase 7: Release |

**Gate:** `LEARNINGS.md` has 1 or more entries, or the entry "no signals yet". `STATE.md` has a next action.

## Profile adjustments

The phase procedures above describe the `product` profile. The other profiles change them as follows. Rows not listed are unchanged.

### prototype

| Phase | Change |
|-------|--------|
| 1 Idea | `BRIEF.md` may be 5 lines: problem, end users, success signal, 1 non-goal, the label "prototype". |
| 2 Discovery | List the top 3 risks only. A go or no-go is still required. |
| 3 Spec | Acceptance criteria may be 1 line per requirement. The human still approves the MVP boundary. |
| 4 Decision lock | Lock only decisions about stored data or authentication. Record everything else as `assumption`. |
| 5 Plan | `ARCHITECTURE.md` may be a short list. `ROADMAP.md` and `WORK_ITEMS.md` are still complete, and the human still reviews them. |
| 6 Implement | Write test work items only for data integrity and trust boundaries. Label all code disposable in `STATE.md` and in the README. |
| 7 and 8 | Skip. Set `STATE.md` status to `shipped` when the human accepts the prototype. |

To turn a prototype into a product, set the profile to `product` in `STATE.md`. Then go back to phase 1 and re-run each gate from phase 1 to phase 5. Fill only the missing evidence. Do not rewrite artifacts that already pass. Review each piece of disposable code with the human before it stays.

### high-risk

| Phase | Change |
|-------|--------|
| 2 Discovery | Add a data classification, a threat model for each trust boundary, and the compliance obligations with their source. |
| 4 Decision lock | Each decision about regulated data, money, or safety needs an ADR and a lock by the human. Never record these decisions as `assumption`. |
| 5 Plan | `ARCHITECTURE.md` adds the security, privacy, migration, and rollback sections. Each permission check gets a test work item. |
| 6 Implement | Each slice gate adds a security review of the changed trust boundaries, recorded in `VALIDATION.md`. |
| 7 Release | Rehearse the rollback before release. Record the rehearsal and a security sign-off by the human in `VALIDATION.md`. |
| 8 Observe | Treat each security or privacy signal as severity `high` and route it before any other learning. |
