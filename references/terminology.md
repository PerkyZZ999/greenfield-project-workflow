# Terminology

This file is the source of truth for naming in this skill. One concept has one canonical term.

Spelling variant: American English.

## Canonical terms

| Canonical | Do not use | Definition |
| --- | --- | --- |
| phase | stage, step of the workflow | One of the 9 workflow stages, numbered 0 to 8 |
| gate | exit condition, exit criteria | The conditions a phase must meet before the agent leaves it |
| slice | milestone, roadmap phase, epic | One vertical, user-visible outcome in `ROADMAP.md` |
| work item | task, ticket, todo | One line in `WORK_ITEMS.md` |
| test work item | test task | A work item that starts with `Test:` |
| the human | the user, the owner | The person who runs this workflow and approves decisions |
| end users | customers | The people the product serves |
| repository | repo, codebase | The version-controlled project folder |
| artifact root | project folder | The folder that holds the workflow files |
| locked decision | binding decision | A decision with status `locked` |
| change-impact loop | reopen process | The procedure that replaces a locked decision |
| loop | track, lane | One of the feedback loops: check, slice, product, decision, release, or production |
| profile | mode | `prototype`, `product`, or `high-risk` |
| spike | experiment, proof of concept | Time-boxed, disposable code that tests one risk |
| check | verification, validation run | A command that verifies code: test, lint, type check, or build |
| evidence | proof | The recorded output of a check, or a decision by the human |

## Overloaded terms and the sense used here

| Term | Sense used in this skill | Other sense, renamed to |
| --- | --- | --- |
| user | not used alone | the human, or end users |
| phase | workflow stage 0 to 8 | a roadmap unit is a slice |
| lock | the verb only | the noun is locked decision |

## Approved abbreviations

| Short | Expansion | Expand on first use |
| --- | --- | --- |
| ADR | architecture decision record | no |
| MVP | minimum viable product | no |
| API | application programming interface | no |
