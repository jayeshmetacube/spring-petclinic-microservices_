# Task B — Trace

> **Setup:** Claude Code 2.1.358 with Opus 5.6, non-interactive mode (`claude -p`), in a clean clone at commit `17339b5`. This task had its own session with read-only tools. There was no project `CLAUDE.md` or custom skill. The user-level RTK hook, which shortens command output, was active.

## Task

Trace adding a visit to a pet, from the user interface to the database and back.

## Prompt(s) Given

```text
Trace what happens when a user adds a visit to a pet, from the UI through the codebase to the database and back. Include file and line references.
```

No follow-up prompts were given for this task.

## Expected Behavior

- Follow the request through the UI, gateway, visits service and database.
- Explain how the new visit gets back to the screen.
- Give file and line references.
- Cover failure handling, and separate confirmed facts from assumptions.

## Actual Behavior and Results

The agent finished in about 57 seconds after reading the frontend, gateway, visits service, customers service and both database schemas.

**The path it traced**

| Step | What happens | Reference |
|---|---|---|
| 1 | The router opens the visits page | `router.js:42-43` |
| 2 | The form POSTs `{date, description}` to `/api/visit/owners/{ownerId}/pets/{petId}/visits` | `VisitsPage.js:35-41` |
| 3 | The HTTP client applies a 15-second timeout | `client.js:49-89` |
| 4 | The gateway removes `/api/visit` and forwards to `lb://visits-service` | gateway `application.yml:29-34` |
| 5 | The controller validates the body, sets `petId` from the URL and saves | `VisitResource.java:56-65` |
| 6 | JPA inserts a row into `visits` | `Visit.java:31-49` |
| 7 | The UI ignores the response body and opens the owner page | `VisitsPage.js:42` |
| 8 | The gateway loads the owner and visits separately, then merges them by pet ID | `ApiGatewayController.java:54-78` |

**Risks it reported**

- The gateway retries a failed POST, so a visit could be saved twice.
- If the visits lookup fails, the owner page shows no visits and no warning.
- The service does not check that the pet exists. HSQLDB accepts the row, while MySQL rejects it through a foreign key.
- The endpoint accepts the JPA entity directly, including `id`, so a crafted request might overwrite a visit.
- Dates could shift by a day in some time zones.

It also noticed that creating a visit has no test in the visits service.

## Issues Found

- **The trace came only from reading code.** The agent said it did not run the application.
- **Several risks are unproven.** It marked the wider retry behavior, the overwrite and the date shift as relying on framework defaults that are not in the repository.
- **External configuration was not inspected.** Datasource settings normally come from the separate configuration repository.
- **Its first command was blocked,** as in Task A.
- **The answer was long.** The main path was mixed with a lot of secondary detail.

## Configuration Improvements

- Document the gateway rule: `/api/{service}/**` loses its first two path segments.
- Note that the HSQLDB and MySQL schemas have different constraints.
- Create a trace workflow with a fixed format: path, references, failure handling, then unverified assumptions.
- Provide a way to start the services and confirm a trace with a real request.
