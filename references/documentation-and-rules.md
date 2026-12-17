# Documentation and agent rules

A new human and a new agent session must both understand the repository. Write only facts that are true now.

## Location of each document

| Content | Location | Create when |
|---------|----------|-------------|
| Workflow state and decisions | Artifact root: `STATE.md`, `DECISIONS.md` | Phases 0 to 5 |
| Shared agent instructions | Root `AGENTS.md` | Real commands and structure exist |
| Cursor-only activation by glob, relevance, or manual mention | `.cursor/rules/*.mdc` | `AGENTS.md` cannot express the activation |
| Long-lived decision rationale | ADR, linked from `DECISIONS.md` | At the lock, if the rationale must last |
| Setup and run | `README.md` | A real setup path works |
| System or feature behavior | The existing `docs/` layout | The behavior exists |

Follow the existing layout of the repository. Do not create empty folders or empty pages.

## Content of AGENTS.md

Keep `AGENTS.md` short. Include these items:

- 1 line that describes the data flow
- A map of the paths
- The exact build and test commands
- The rules for all code: no secrets in docs, generated files come from the generator, fix code instead of weakening a test
- Links to deeper docs, each with the condition to read it

Run each command before you write it in `AGENTS.md`. If a command does not exist yet, add a work item. Do not write the command.

Add a nested `AGENTS.md` only if a subtree has different rules.

## Known client behavior

These facts depend on client versions and go out of date. Before you rely on one, verify it against the current documentation of the client. If a fact is wrong, update this list.

- OpenCode V2 does not load the `instructions` array in `opencode.json`. Verify the client version before you use configuration-loaded rules.
- OpenCode V2 merges all `AGENTS.md` files and does not resolve conflicts.
- Cursor ignores plain `.md` files in `.cursor/rules/`. Cursor reads only `.mdc` files with front matter.
- Do not copy the content of `AGENTS.md` into a `.mdc` file.
- Put global rules in the root `AGENTS.md`, so that no nested file contradicts them.

## Docs and code stay equal

- Each slice updates the docs and tests for the behavior that the slice changes, in the same change.
- At release, compare the links, commands, environment variable names, and ADR statuses with the code.
- A command that did not run is unverified. Do not report it as passed.
- If an agent repeats a mistake, add the smallest correction. Put it in a root rule, a scoped rule, an ADR, or a regression test.
