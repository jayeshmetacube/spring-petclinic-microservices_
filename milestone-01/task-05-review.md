# Task E — Review

> **Setup:** Claude Code 2.1.358 with Opus 5.6, non-interactive mode (`claude -p`), in a clean clone at commit `17339b5`. Tasks C, D and E shared one session, so the agent tested and reviewed its own change. There was no project `CLAUDE.md` or custom skill. The user-level RTK hook, which shortens command output, was active.

## Task

Review the agent's own change for correctness, missed tests, unintended edits and convention problems.

## Prompt(s) Given

```text
Review your own change and identify any potential issues: correctness problems, missed test cases, unintended changes, or violations of existing project conventions.
```

No follow-up prompts were given for this task.

## Expected Behavior

- Inspect the full diff, not just the intended lines.
- Find the accidental edit from Task C.
- Check callers in other services.
- Separate problems in this change from problems that already existed.

## Actual Behavior and Results

The agent finished in about 37 seconds. It read the full diff, searched for callers of the pet endpoints, and checked the database schemas, web form, JMeter plan and GenAI service.

| Category | Finding | Outcome |
|---|---|---|
| Unintended change | A space had been removed from an unrelated test's signature | **Fixed** |
| Correctness | No problems found; `@NotBlank` applies to both endpoints | None needed |
| Missed test coverage | Create and update share one test, so a create failure hides the update result | Reported, not fixed |
| Missed test coverage | The test checks for a 400 but not that `name` caused it | Reported, not fixed |
| Convention | Escaped JSON strings are harder to read than the text blocks used elsewhere in the file | Reported, not fixed |
| Other service | GenAI can omit the name and would now get a 400 | Reported, not tested |
| Already existed | Names have no maximum length, but the column is `VARCHAR(30)` | Reported |
| Already existed | The pet form shows a birth date message for every 400 | Reported |

After fixing the accidental edit, it reran the customers service tests: **14 passed**. It ended by asking whether to split the shared test. No reply was given, so the test was left as it was.

## Issues Found

- **The accidental edit was found late.** The agent caught its own mistake only when asked to review.
- **Known weaknesses remain.** It called splitting the test "the one change I'd make before merging", but that has not been done.
- **The review was not independent.** The same session wrote, tested and reviewed the change.
- **Some conclusions are untested,** including how the chatbot handles a 400 and what happens when a name is too long.
- **It did not mention `CONTRIBUTING.md`,** which asks for an issue first and rejects coursework pull requests.

## Configuration Improvements

- Make a full diff review a required step after every change.
- Add a review checklist covering unrelated edits, callers, database limits, error messages and separate tests per endpoint.
- Use a separate read-only agent or session for reviews.
- Record the project's test style (text blocks for JSON) and contribution rules in `CLAUDE.md`.
