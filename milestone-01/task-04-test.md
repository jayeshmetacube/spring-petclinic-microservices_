# Task D — Test

> **Setup:** Claude Code 2.1.358 with Opus 5.6, non-interactive mode (`claude -p`), in a clean clone at commit `17339b5`. Tasks C, D and E shared one session, so the agent tested and reviewed its own change. There was no project `CLAUDE.md` or custom skill. The user-level RTK hook, which shortens command output, was active.

## Task

Identify the right tests for the change, run them and interpret the results.

## Prompt(s) Given

```text
Identify and run the appropriate tests for your change, and tell me what the results mean.
```

No follow-up prompts were given for this task.

## Expected Behavior

- Choose the correct Maven module and test class.
- Run the tests successfully.
- Show that the new tests detect the original bug.
- Explain what the results do not prove.

## Actual Behavior and Results

The agent finished in about 44 seconds. It chose `PetResourceTest` as the relevant class. It also decided that passing tests were not enough evidence, so it temporarily restored the old rule to see whether the new tests would fail.

| Run | Command | Result |
|---|---|---|
| Old `@Size(min = 1)` rule | `./mvnw test -pl spring-petclinic-customers-service -Dtest=PetResourceTest` | 13 run, **3 failed** |
| `@NotBlank` restored | `./mvnw test -pl spring-petclinic-customers-service` | 14 run, **0 failed** |

It then used `git diff` to confirm that the fix was back in place.

**How it interpreted the results**

- The missing, `null` and whitespace cases failed as expected: `Status expected:<400> but was:<404>`.
- It explained the 404 correctly. The request passed validation and stopped at the owner lookup, because the test had not set up an owner.
- The empty-string case passed both times because the old rule already rejected it.
- Connection errors in the log came from Config Server and Zipkin not running, and did not affect the results.

## Issues Found

- **The update endpoint was not shown failing on the old code.** Create and update share one test, which stops at the first failure. The agent reported this limitation itself.
- **It edited production code to run the check.** It restored the file, but an interruption could have left the old rule in place.
- **It tested only the customers service.** It did not run the other modules or explain why that was enough, though it did say the frontend and gateway were untested.
- **The repositories were mocked,** so no real database was involved.
- **One command was blocked.** A `sed` edit needed approval, so it used the edit tool instead.

## Configuration Improvements

- Document the commands for a single class, a single module and the full build.
- Define when the full build is needed.
- Ask for separate tests for each endpoint, so one failure does not hide another.
- Suggest using a separate Git worktree when checking tests against old code.
