# Knowledge Inventory

Where the knowledge in [agent-context-requirements.md](agent-context-requirements.md) can be found, how easily an unconfigured agent can find it, and how far each source can be trusted.

**How this was investigated**

- Each task was given to a separate Claude Code session with read-only tools and no project configuration, in a clean copy of commit `17339b5`. The sessions were asked for source references.
- Important findings were then checked against the source. Some were also tested by sending requests to the Customers Service, running in a separate copy with the `test` profile and HSQLDB.
- The user-level RTK hook, which shortens command output, was active as in Milestone 1.

**Path prefixes**

| Prefix | Path |
|---|---|
| `CS/` | `spring-petclinic-customers-service/src/main/java/org/springframework/samples/petclinic/customers/` |
| `CR/` | `spring-petclinic-customers-service/src/main/resources/` |
| `CT/` | `spring-petclinic-customers-service/src/test/` |
| `GW/` | `spring-petclinic-api-gateway/src/main/` |
| `AI/` | `spring-petclinic-genai-service/src/main/java/org/springframework/samples/petclinic/genai/` |

## A. Knowledge Availability and Discoverability

| Knowledge Item ID | Source / Location | Discovery Path | Discoverable? | How Knowledge Is Established | Authority / Currency |
|---|---|---|---|---|---|
| **K01** | Source 1: API specification — none identified | Searches for OpenAPI, Swagger and springdoc found nothing | No | Not Established | No authoritative contract exists in the repository |
| | Source 2: `CS/web/OwnerResource.java:57-91` | Search for owner endpoints | Yes | Implementation Evidence | Current behavior, not proof of intent |
| | Source 3: Owner API tests — none identified | List the service's tests; only `PetResourceTest` and `KubernetesProfileTests` exist | No | Not Established | No tested expectations for owners |
| **K02** | Source 1: `CS/web/OwnerRequest.java:6-12` | Search for `@Valid` or `@NotBlank` | Yes | Implementation Evidence | Current request rules |
| | Source 2: `CS/model/Owner.java:45-64` | Follow the controller to the entity | Yes | Implementation Evidence | Repeats the same rules at the persistence layer |
| | Source 3: `spring-petclinic-customers-service/pom.xml:82-85` and the published POM of `chaos-monkey-spring-boot` 4.0.0 | Notice that no POM declares a validation library, then inspect dependencies | Partial | Inferred | Validation arrives indirectly through this dependency |
| **K03** | Source 1: `CS/web/ResourceNotFoundException.java:6` | Follow exceptions from the controller | Yes | Implementation Evidence | Defines the 404 response |
| | Source 2: Custom error handler — none identified | Searches for `@ControllerAdvice`, `@ExceptionHandler` and `ProblemDetail` found nothing | Yes | Inferred | Spring Boot defaults apply; requests to the running service confirmed this |
| | Source 3: `GW/resources/static/scripts/state/errors.js:22-26` | Search for how the UI handles errors | Yes | Implementation Evidence | Shows what the UI can display, not what the API promises |
| **K04** | Source 1: `CS/model/Owner.java:37-67` | Follow the repository to the entity | Yes | Implementation Evidence | Current data model |
| | Source 2: `CS/web/mapper/OwnerEntityMapper.java:11-18` | Follow `createOwner` | Yes | Implementation Evidence | Mapping is written by hand, field by field |
| | Source 3: `CR/db/hsqldb/schema.sql:17` | Search for `telephone` | Yes | Implementation Evidence | Default database; `VARCHAR(12)` |
| | Source 4: `CR/db/mysql/schema.sql:17` | Search for `telephone` | Yes | Implementation Evidence | MySQL profile; `VARCHAR(20)`, which conflicts with HSQLDB |
| | Source 5: `CR/db/hsqldb/data.sql:8-17` and `CR/db/mysql/data.sql` | Check the files beside the schema; a `telephone` search misses them | Partial | Implementation Evidence | Rows are inserted by position, so they depend on the column count |
| **K05** | Source 1: `README.md:20-30` | Read the architecture section | Yes | Documented | Describes services, but not which ones copy owner fields |
| | Source 2: `GW/java/org/springframework/samples/petclinic/api/dto/OwnerDetails.java:25-32` | Search the whole repository for `telephone` | Partial | Implementation Evidence | Current gateway response for the owner details page |
| | Source 3: `GW/resources/static/scripts/pages/OwnerFormPage.js:34-40` | Same search | Partial | Implementation Evidence | Current list of fields the UI sends |
| | Source 4: `AI/dto/OwnerDetails.java:25-33` and `AI/PetclinicTools.java:76-81` | Same search | Partial | Implementation Evidence | Separate copies used by the chatbot |
| **K06** | Source 1: Business rules document — none identified | Searches of the README and docs found no validation rules | No | Not Established | No product authority for phone formats |
| | Source 2: `CS/web/OwnerRequest.java:10-12` | Search for `telephone` | Yes | Implementation Evidence | Enforced rule: a number with up to 12 integer digits |
| | Source 3: `GW/resources/static/scripts/pages/OwnerFormPage.js:96` | Search for `telephone` | Yes | Implementation Evidence | UI rule: 1–12 digits only, which is stricter than the API |
| | Source 4: `AI/PetclinicTools.java:44-47` | Search for `phone` | Partial | Implementation Evidence | The chatbot asks for a 10-digit number, which conflicts with both |
| **K07** | Source 1: `CR/application.yml` | Open the service's configuration | Yes | Implementation Evidence | Profile and import settings only |
| | Source 2: `spring-petclinic-config-server/src/main/resources/application.yml:7`, which points to <https://github.com/spring-petclinic/spring-petclinic-microservices-config> | Follow the config import to Config Server, then open the external URL | Partial | Implementation Evidence | Authoritative for Spring Cloud mode, but versioned separately |
| | Source 3: `charts/petclinic/templates/_config.tpl` | Search the Helm chart for database settings | Partial | Implementation Evidence | Authoritative for Kubernetes mode; a copy that must be kept in step |
| | Source 4: `README.md:236-265` | Read the database section | Yes | Documented | Partly outdated: names `initialization-mode`, but the configuration uses `spring.sql.init.mode` |
| **K08** | Source 1: `.editorconfig` | List the root files | Yes | Documented | Authoritative for formatting only |
| | Source 2: `CS/web/OwnerRequest.java`, `CS/web/PetRequest.java` and `CS/web/mapper/OwnerEntityMapper.java:9` | Compare similar classes | Yes | Inferred | Common patterns, not stated rules |
| **K09** | Source 1: Migration tool or upgrade guide — none identified | Searches for Flyway and Liquibase found nothing | No | Not Established | No defined process for changing an existing database |
| | Source 2: `CR/db/mysql/schema.sql:11` | Read the MySQL schema | Yes | Implementation Evidence | `CREATE TABLE IF NOT EXISTS` does not alter an existing table |
| | Source 3: `charts/petclinic/README.md:176-177` | Read the chart's uninstall section | Partial | Documented | States that MySQL data is kept and reused |
| **K10** | Source 1: `CONTRIBUTING.md:33-34` | Read the contribution guide | Yes | Documented | Authoritative for the required test commands |
| | Source 2: `CT/java/org/springframework/samples/petclinic/customers/web/PetResourceTest.java:34-45` | List the service's tests | Yes | Implementation Evidence | Pattern for controller tests; covers pets only |
| | Source 3: `CT/resources/application-test.yml:5-11` | Open the test configuration | Yes | Implementation Evidence | Names the HSQLDB scripts, but controller tests replace the repositories with mocks |
| **K11** | Source 1: `CONTRIBUTING.md:5-35` | List the root files | Yes | Documented | Authoritative: open an issue first, include tests, no coursework |
| | Source 2: `.github/PULL_REQUEST_TEMPLATE.md:14-20` | Browse `.github/` | Yes | Documented | Authoritative pull request checklist |
| | Source 3: Defect investigation or feature workflow — none identified | No such guide in the README, docs or contribution guide | No | Not Established | Only the submission steps are defined |
| **K12** | Source 1: `.github/workflows/maven-build.yml` | Browse `.github/workflows/` | Yes | Implementation Evidence | Runs `mvn -B package` on Java 17 |
| | Source 2: `.github/workflows/js-tests.yml` | Browse `.github/workflows/` | Yes | Implementation Evidence | Runs only when frontend scripts, their tests or the workflow change |
| | Source 3: `.github/workflows/helm-kind-test.yml` | Browse `.github/workflows/` | Yes | Implementation Evidence | Runs only for chart or workflow changes, so not for these tasks |

### Knowledge Gaps by Item

| ID | Gap |
|---|---|
| K01 | No specification and no owner tests, so intended behavior cannot be separated from current behavior |
| K02 | Validation depends on a library that no POM in the repository declares |
| K03 | The error format is a framework default. The UI looks for field details in `errors`, but the API does not send them. |
| K04 | The phone column is 12 characters in one schema and 20 in the other, with no explanation. Request fields have no maximum length to match their columns. |
| K05 | No document lists the places that repeat the owner fields |
| K06 | The API, UI and chatbot apply three different phone rules |
| K07 | Important settings are in another repository, and the README names an outdated setting |
| K08 | Conventions must be worked out from examples |
| K09 | There is no process for updating an existing database |
| K10 | No test covers owner endpoints or owner persistence |
| K11 | The steps for investigating a defect or checking a cross-service change are not described |
| K12 | CI does not test the MySQL scripts, or the UI, gateway and Customers Service together |

### Observed Owner API Behavior

These results support K01–K04 and K06. They show what the service does now, **not what it is supposed to do**.

| Request | Result |
|---|---|
| POST with a blank first name, letters in the phone, or a 13-digit phone | 400 |
| POST with malformed JSON | 400 |
| POST with phone `1E5` or `-5` | **201, stored as sent** |
| POST with a 31-character first name | **500** (the column allows 30) |
| POST with an unknown `alternateTelephone` field | **201, field silently ignored** |
| PUT to an owner that does not exist | 404 |
| GET an owner that does not exist | **200 with `null`** |
| GET or PUT with owner ID `0` | 400 |

Error bodies contained only `timestamp`, `status`, `error` and `path`. They did not say which field was invalid.

### Authority, Currency and Consistency Considerations

- **K01 — Code is not a contract.** An unknown owner returns 404 on update but 200 with `null` on read. The UI handles the `null` by showing "Owner not found". Without a specification or test, neither response can be called a defect. The person assigning Task A must supply the expected behavior.
- **K06 — Three sources disagree.** The API accepts `1E5` and `-5`, the UI accepts only digits, and the chatbot asks for exactly 10 digits. The API rule is the one enforced, but that does not make it the intended rule. The alternate phone should not copy it without a decision.
- **K04 — The schemas conflict.** Neither column size can be assumed correct. The 12-digit API limit matches HSQLDB, which suggests 12 is intended, but this is an inference.
- **K07 — The README is partly out of date.** It says to set `initialization-mode`, but the external configuration (commit `4d2be48`, 2026-12-06) uses `spring.sql.init.mode`. For current behavior, the configuration is the better source.

## B. Significant Context Gaps and Configuration Improvements

These are suggestions only. Nothing was configured.

| Knowledge Item ID | Context Gap | Potential Impact | Suggested Configuration Improvement |
|---|---|---|---|
| **K01** | There is no intended owner API contract: no specification, no owner tests and no documented error format | **Task A:** the agent may "fix" intended behavior or miss a real defect, such as the 500 for a long name. **Task B:** it must guess the field name, its format, and whether a PUT without the field clears it. | **Project Knowledge:** add an owner API reference, approved by the team, with fields, limits, status codes and error format. **Project Instructions:** tell the agent to ask when expected behavior is not documented. |
| **K05** | Owner fields are repeated in the gateway, web UI and GenAI service, but no document says so | **Task B:** the gateway would leave the field out of the owner details response. The edit form sends a fixed list of fields and PUT overwrites the whole record, so **saving any edit in the UI would erase the alternate phone**. | **Project Knowledge:** add a map of every place that uses owner data. **Skill:** provide an "add an owner field" checklist covering the request, entity, mapper, schemas, seed data, gateway, UI, GenAI service and tests. |
| **K09** | There is no process for changing a database that already exists | **Task B:** existing MySQL tables would not get the new column, so owner queries would fail. In a test copy, adding the column without updating the seed data **stopped the service from starting** (`row column count mismatch`). | **Workflow:** define steps for schema changes: update both schemas and both seed files, write the MySQL upgrade step, then check new and existing databases. **Automation:** add a CI check that runs both sets of SQL scripts. |

**What was and was not tested:** the seed data failure was reproduced with HSQLDB. The UI data loss and the MySQL upgrade failure are inferred from the code.

### How the Unconfigured Agent Performed

- **It found most implementation knowledge without help.** One search for `telephone` led to the gateway, UI and GenAI copies. K05 is rated *Partial* because this relies on the agent choosing to search outside the Customers Service.
- **It could not read the external configuration.** It found the repository address, but its network request needed approval. K07 is rated *Partial* for this reason.
- **It did not invent a contract.** The Task A session said that no source established a defect, and asked for the failing request and expected response. The prompt had told it not to make assumptions, so a less careful prompt might give a different result.
- **It left some findings unproven.** It predicted the 500 for long names, the acceptance of negative phone numbers and the seed data failure. All three were confirmed later by testing.
