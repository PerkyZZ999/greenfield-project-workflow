---
name: greenfield-project-workflow
description: >-
  Runs a greenfield build from a raw idea through locked decisions,
  architecture, a full roadmap with one-line work items, vertical-slice
  implementation, release, and production learning. Resumes from on-disk state
  instead of restarting. Use when starting a new product, app, or service, or
  when resuming that pipeline, even if the request does not say "workflow". Do
  not use for bugfixes, refactors, or feature work in an already-shipping
  repository unless this workflow is explicitly requested.
metadata:
  version: "2.2.0"
---

# Greenfield project workflow

This workflow takes a raw idea to shipped code in 9 phases. All state stays on disk, so any session can resume the work. The workflow does not depend on a technology stack.

Terms in this skill have one meaning each. See [the terminology](references/terminology.md).

## Phases

| # | Phase | Output | Gate |
|---|-------|--------|------|
| 0 | Intake | `STATE.md` | Profile, goal, and next action recorded |
| 1 | Idea | `BRIEF.md` | The human approves problem, end users, non-goals, success signal |
| 2 | Discovery | Risks and constraints in `BRIEF.md` | No unaddressed show-stopper; go or no-go recorded |
| 3 | Spec | `REQUIREMENTS.md` | Each MVP requirement has acceptance criteria; the human approves the MVP |
| 4 | Decision lock | `DECISIONS.md` | The human locks each consequential decision |
| 5 | Plan | `ARCHITECTURE.md`, `ROADMAP.md`, `WORK_ITEMS.md` | All slices and work items written; the human reviewed them |
| 6 | Implement | Code, tests, docs | All slices done; all checks pass |
| 7 | Release | `RELEASE.md` | Checklist complete; the human approves the release |
| 8 | Observe | `LEARNINGS.md` | Each learning routed to a loop |

The steps for each phase are in [the phase procedures](references/phases.md).

## Procedure for each invocation

1. Find the artifact root: `project/` inside the existing docs folder of the repository, or `docs/project/` if the repository has no docs folder.
2. If `STATE.md` exists, compare it with the repository. If they disagree, trust the repository and correct `STATE.md`.
3. If `STATE.md` does not exist, inspect the repository, then create `STATE.md` from what you find.
4. Do the work of the current phase.
5. Read a reference file only when the current phase needs it.
6. Before you leave a phase, verify its gate.
7. Record the gate evidence in `VALIDATION.md`.
8. Write 1 concrete next action in `STATE.md`.

## Profile

Select 1 profile and record it in `STATE.md`:

| Profile | Use when | Effect |
|---------|----------|--------|
| `prototype` | The code is disposable | Lighter phases 1 to 5; skips phases 7 and 8; all code labeled disposable |
| `product` | Default | All phases and all gates |
| `high-risk` | Regulated data, money, or safety | Extra security, privacy, compliance, migration, and rollback evidence, each reviewed by the human |

The exact changes for each phase are in [the profile adjustments](references/phases.md#profile-adjustments).

Write code before phase 4 only as a spike. A spike has a time limit and a "disposable" label. Do not move spike code into production without a review by the human.

## Roadmap and work items

In phase 5, write all slices into `ROADMAP.md`. Then write all work items for all slices into `WORK_ITEMS.md`. A work item is 1 line of 25 words or fewer, not counting its IDs. If a work item needs more words, split it into 2 or more work items. The human must review the full list quickly.

The format and the rules are in [the work item rules](references/work-items-and-testing.md).

## Tests

Write a test only for code that can fail in a way that matters:

- Business rules
- Data integrity
- Trust boundaries
- Complex logic
- Each fixed bug

Do not test trivial code or framework behavior. If a test still passes after you break its code, the test is useless. Fix the test or delete it.

The full rules are in [the test rules](references/work-items-and-testing.md#tests).

## Approvals from the human

Get approval from the human before you do these actions:

- Commit the MVP scope.
- Lock a consequential decision about architecture, a vendor, data, or authentication.
- Start implementation from the work item list.
- Do a destructive or irreversible action.
- Use credentials, paid services, or legal commitments.
- Release to production.

Put related questions into 1 checkpoint. Give a recommended default for each question. Decide reversible, local details yourself.

## Rules

- A checkbox is not evidence. Report a check as passed only if the check ran and passed.
- Do not edit a locked decision. Propose a replacement and run [the change-impact loop](references/decisions-and-loops.md).
- If a gate fails, stay in the phase or go back to the earliest phase at fault. Record the cause.
- Keep the trace from requirement to slice to work item to test or evidence.
- If a test fails, fix the code. Change the test only when the requirement changes or the test contradicts the acceptance criteria. Record the reason in `VALIDATION.md`.
- Write docs only for what exists. See [the documentation rules](references/documentation-and-rules.md).
- When you resume, do not write the earlier artifacts again unless a loop requires a change.

## Reference files

| Need | File |
|------|------|
| Phase steps and gates | [phases.md](references/phases.md) |
| Roadmap, work items, tests | [work-items-and-testing.md](references/work-items-and-testing.md) |
| Locked decisions and feedback loops | [decisions-and-loops.md](references/decisions-and-loops.md) |
| `AGENTS.md`, README, doc drift | [documentation-and-rules.md](references/documentation-and-rules.md) |
| Canonical terms | [terminology.md](references/terminology.md) |
| Artifact templates | [project-artifacts.md](assets/project-artifacts.md) |

The file [evaluation.md](references/evaluation.md) tests this skill. Do not read it during a build.
