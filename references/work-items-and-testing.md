# Roadmap, work items, and tests

## Roadmap

`ROADMAP.md` covers the full path from an empty repository to a complete MVP. Each slice is a vertical, user-visible outcome. Each slice has acceptance criteria and a list of the requirements that it covers.

Order the slices so that each slice builds on the previous slice. The first slice produces software that runs.

## Work items

After the roadmap, write all work items for all slices into `WORK_ITEMS.md`. The human reviews this list, so each line must be fast to read.

Each work item obeys these rules:

- The work item is 1 line of 25 words or fewer. The work item ID and the requirement ID do not count.
- If a work item needs more words, split it into 2 or more work items.
- The line starts with a verb.
- The line names the concrete target: an endpoint, a table, a screen, or a function.
- The line ends with the requirement ID, for example `(R-001)`.
- The line has no sub-bullets and no second paragraph.
- 1 work session can complete and verify the work item.
- A test work item is a separate line that starts with `Test:`.
- A test work item names the bug that the test catches.

### Format

```markdown
# Work items

## S1 Save and list links
- [ ] W-001 Create SQLite schema for links: id, url, title, created_at (R-001)
- [ ] W-002 Add POST /links that validates the URL and stores it (R-001)
- [ ] W-003 Test: POST /links rejects non-http URLs with 400 and stores nothing (R-001)
- [ ] W-004 Add GET /links returning links newest first (R-001)
- [ ] W-005 Test: GET /links returns three seeded links newest first (R-001)

## S2 Tags and filters
- [ ] W-006 Add tags table and link_tags join with unique (link_id, tag) (R-002)
```

### Split a long work item

This work item is too long:

> Build the auth system with signup, login, password reset by email, session handling, and rate limiting on login attempts.

Split it into 1 work item for each action:

```markdown
- [ ] W-020 Add POST /signup that hashes the password and creates the user (R-005)
- [ ] W-021 Add POST /login that checks the hash and issues a session cookie (R-005)
- [ ] W-022 Test: login with a wrong password returns 401 and no cookie (R-005)
- [ ] W-023 Add password-reset email with a single-use, expiring token (R-006)
- [ ] W-024 Test: a reset token fails on second use and after expiry (R-006)
- [ ] W-025 Rate-limit POST /login to 5 attempts per minute per IP (R-007)
```

### Maintain the list

- When a work item is complete, check it off. Do not delete completed work items.
- If you find new work, add a work item under the correct slice with the next ID.
- If a work item becomes unnecessary, strike it through and give the reason.

Example of a dropped work item: `- [ ] ~~W-030 Add CSV export~~ dropped: covered by W-028`.

## Tests

A test exists to catch a bug. Write fewer tests, and make each test precise.

Write tests for these areas:

- Business rules and calculations: money, quotas, dates, state transitions
- Data integrity: uniqueness, persistence, migrations, no partial writes
- Trust boundaries: input validation, authentication, permission checks
- Complex logic: parsers, algorithms, branches that are easy to get wrong
- Each fixed bug: a regression test that fails before the fix

Do not write tests for these areas:

- Trivial code: getters, setters, constants, wiring
- Behavior of a framework or a library that you did not write
- Snapshots of markup and style details
- A mock call, when the test asserts nothing else

### Each test must be able to fail

1. Assert a concrete outcome: an exact value, a status code, or a database row.
2. Do not assert only "is defined" or "does not throw".
3. Test through the public interface.
4. Mock only external systems: network, clock, payment provider. Do not mock your own logic.
5. After you write a test, break the code that the test covers with 1 small edit. For example, invert a condition or remove a check.
6. Run the test. The test must fail.
7. If the test passes, rewrite the test or delete the test.
8. Restore the code by reverting that exact edit. Do not use `git checkout` or `git restore` on the file: it discards your uncommitted work.
9. Run `git diff` on the file and confirm that the break is gone. Run the test. The test must pass.

If a test fails during implementation, fix the code. Change the assertion only in these cases:

- The requirement changes. Update the requirement in the same change.
- The test contradicts the acceptance criteria, so the test itself is wrong. Fix the test to match the criteria and record the reason in `VALIDATION.md`.

Never weaken an assertion only to make it pass.

Write the test strategy once in `ARCHITECTURE.md`. Write each specific test as a test work item in `WORK_ITEMS.md`.
