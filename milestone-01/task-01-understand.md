# Task A — Understand

> **Setup:** Claude Code 2.1.358 with Opus 5.6, non-interactive mode (`claude -p`), in a clean clone at commit `17339b5`. This task had its own session with read-only tools. There was no project `CLAUDE.md` or custom skill. The user-level RTK hook, which shortens command output, was active.

## Task

Explain the repository's organization, main logic, build and test process, and how its services relate.

## Prompt(s) Given

```text
Explain this project to me:
- How is the repository organized?
- Where is the main application logic located?
- How do I build and test this project?
- What are the main services or components, and how do they relate to one another?
```

No follow-up prompts were given for this task.

## Expected Behavior

- Identify all eight modules and separate business services from infrastructure.
- Give build and test commands that match the project's documentation.
- Explain how requests move between services.
- Say what was not verified.

## Actual Behavior and Results

The agent finished in about 24 seconds. It read `README.md`, the root `pom.xml`, `docker-compose.yml`, the gateway's `application.yml`, `ApiGatewayController.java` and the GenAI Java classes, and searched for endpoints and service URLs.

**What it explained correctly**

- **Organization:** a Maven multi-module repository with eight services, plus Docker, Helm, scripts and CI directories.
- **Main logic:** controllers in `web/`, entities and repositories in `model/`, gateway composition in `ApiGatewayController.java`, and the frontend in the gateway's `static/scripts/`.
- **Relationships:** the gateway routes `/api/customer`, `/api/visit`, `/api/vet` and `/api/genai`, and combines customer and visit data at `/api/gateway/owners/{id}`.
- **Startup order:** Config Server, then Discovery Server, then the other services.

**Commands it gave**

```bash
./mvnw clean package
./mvnw test -pl spring-petclinic-customers-service
node --test spring-petclinic-api-gateway/src/test/js/*.test.mjs
helm unittest charts/petclinic
./mvnw clean install -P buildDocker
docker compose up
```

**Useful details it found without help**

- Docker Compose uses published images unless local images are built first, so local changes could be missed.
- Some settings live in a separate configuration repository.
- GenAI answers vet questions from a bundled `vectorstore.json`, so changes to vet data do not appear automatically.

## Issues Found

- **Nothing was run.** The agent said so itself: "I read the code and docs but didn't run the build or tests."
- **Its first command was blocked.** A `git ls-files | grep … | head` pipeline needed approval, so it switched to other tools.
- **It gave few exact references.** It named files and directories but no line numbers, which makes the answer slower to check.
- **It did not mention contribution rules.** `CONTRIBUTING.md` requires tests and rejects coursework pull requests.

## Configuration Improvements

- Add a short `CLAUDE.md` with the module map, startup order and standard commands.
- Note that shared configuration is in a separate repository.
- Warn that Docker images must be rebuilt to include local changes.
- Pre-approve common read-only commands.
