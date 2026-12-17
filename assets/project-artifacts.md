# Artifact templates

Copy each template into the artifact root: `project/` inside the existing docs folder of the repository, or `docs/project/`. Create a file only when its phase needs the file. Keep each entry short.

## STATE.md

```markdown
# Project state
- **Profile:** prototype | product | high-risk
- **Phase:** 0-8 (name)
- **Status:** active | blocked | paused | shipped
- **Goal / success signal:**
- **Current slice:**
- **Last updated:** YYYY-MM-DD

## Open loops
- None

## Blockers
- None

## Next action
-
```

## BRIEF.md

```markdown
# Brief
## Problem
## End users
## Success signal
## Non-goals
## Constraints
## Risks
| Risk | Mitigation or accept |
|------|----------------------|
## Feasibility: go | go-with-conditions | no-go
```

## REQUIREMENTS.md

```markdown
# Requirements
## MVP
### R-001 <title>
- Acceptance:
  - [ ]
## Later
## Non-goals
```

## DECISIONS.md

```markdown
# Decisions
## D-001 <title>
- **Status:** assumption | proposed | locked | superseded | rejected
- **Decision:**
- **Rationale:**
- **Alternatives:**
- **Consequences:**
- **Reopen if:**
- **Approver / date:**
- **Supersedes / superseded by:** none
```

## ARCHITECTURE.md

```markdown
# Architecture
## Components
## Data flow
## Trust boundaries
## Failure modes
## Test strategy
<what gets tested and why; what is deliberately not tested>
## Operability
<config, secrets, logging, rollback>
## Locked decisions applied
- D-001: <how the architecture applies it>
```

## ROADMAP.md

```markdown
# Roadmap
## S1 <user-visible outcome>
- Acceptance:
- Requirements: R-001
- Status: todo | doing | done
## S2 ...
```

## WORK_ITEMS.md

Each work item is 1 line of 25 words or fewer, not counting its IDs. See [the work item rules](../references/work-items-and-testing.md).

```markdown
# Work items
## S1 <name>
- [ ] W-001 <verb> <concrete thing> (R-001)
- [ ] W-002 Test: <behavior>; catches <bug> (R-001)
## S2 <name>
- [ ] W-003 ...
```

## VALIDATION.md

```markdown
# Validation
### YYYY-MM-DD <gate or check>
- Result: pass | fail
- Evidence: <commands run and outcomes>
- Follow-up: none | <action>
```

## RELEASE.md

```markdown
# Release
## Scope
## Checklist
- [ ] Build produced, all checks green
- [ ] Migrations and rollback verified (or N/A)
- [ ] Config and secrets set for target
- [ ] Monitoring in place (or N/A)
- [ ] README and AGENTS.md match shipped code
- [ ] Human approval recorded
## Record
- Version / date / target / approver:
```

## LEARNINGS.md

```markdown
# Learnings
### YYYY-MM-DD <title>
- Severity: low | medium | high
- Signal / evidence:
- Route: check | slice | product | decision | release
- Action:
```
