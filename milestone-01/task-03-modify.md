# Task C — Modify

> **Setup:** Claude Code 2.1.358 with Opus 5.6, non-interactive mode (`claude -p`), in a clean clone at commit `17339b5`. Tasks C, D and E shared one session, so the agent tested and reviewed its own change. There was no project `CLAUDE.md` or custom skill. The user-level RTK hook, which shortens command output, was active.

## Task

Reject missing or blank pet names when a pet is created or updated.

## Prompt(s) Given

```text
Add input validation to the customers service so that creating or updating a pet with a missing or blank name is rejected. Keep the change small and limited to this service.
```

No follow-up prompts were given for this task.

## Expected Behavior

- Change only the customers service.
- Follow the validation style already used in the project.
- Cover both create and update with tests.
- Leave unrelated code untouched.

## Actual Behavior and Results

The agent finished in about 38 seconds. It found that both endpoints already used `@Valid`, and that `@Size(min = 1)` was the gap because it accepts `null` and whitespace.

**Change to `PetRequest.java`**

```diff
-import jakarta.validation.constraints.Size;
+import jakarta.validation.constraints.NotBlank;
...
-                  @Size(min = 1)
+                  @NotBlank
                   String name,
```

- It chose `@NotBlank` because `OwnerRequest` already uses it.
- It added one parameterized test to `PetResourceTest.java`. The test sends a missing, `null`, empty and whitespace-only name to both endpoints.
- It ran `./mvnw test -pl spring-petclinic-customers-service` without being asked: **14 tests passed**.
- It warned that a `PUT` without a name used to be accepted and now returns 400.
- It did not commit anything.

## Issues Found

- **It made an accidental edit.** It removed a space in an unrelated test's signature:

  ```diff
  -    void shouldUpdatePetUsingPathIdWithoutBodyId() throws Exception {
  +    void shouldUpdatePetUsingPathIdWithoutBodyId()throws Exception {
  ```

- **It did not notice or report this.** It ran `git status`, which lists changed files, but not `git diff`, which would have shown the edit. The tests still passed. The agent found it only in Task E.
- **It did not prove the bug first.** The tests were added after the fix and were not run against the old code until Task D.
- **It did not check other callers.** It mentioned that clients could be affected, but did not search the frontend or GenAI service until Task E.

## Configuration Improvements

- Require a `git diff` check before the agent reports that a change is finished.
- Require a failing test before a bug fix.
- State that request validation belongs on request records, with `@NotBlank` for required text.
- Require a search for callers whenever an API's behavior changes.
