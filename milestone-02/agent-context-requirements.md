# Agent Context Requirements

Project knowledge a coding agent needs for two hypothetical tasks in the Customers Service. Neither task was implemented.

- **Task A — Investigate a customer API defect:** find out how invalid input and error responses are handled, and where a correction would likely be needed.
- **Task B — Add a customer data field:** accept, store and return an optional alternate contact phone number.

In this project, a customer is called an **owner**. The sources and assessment for each item are in [knowledge-inventory.md](knowledge-inventory.md).

| ID | Knowledge Area | Knowledge Item | Required For | Why the Agent Needs It | Risk if Missing |
|---|---|---|---|---|---|
| K01 | Technical Design | Intended owner API contract: fields, status codes and error format | Both | Task A needs an expected result to compare against. Task B changes the contract. | The agent treats current behavior as intended, or invents a contract |
| K02 | Existing Implementation | Current owner input validation, and what enables it | Both | Shows which input is rejected today, and which rules the new field should follow | Wrong diagnosis, or a new field that is accidentally required |
| K03 | Existing Implementation | How errors become HTTP responses | Task A | Shows whether a problem comes from validation, the controller, the database or framework defaults | The fix goes in the wrong layer |
| K04 | Technical Design | Owner data model, mapping and database schemas | Both | Task B must update every layer. Column limits also explain some Task A failures. | The value is silently lost, or the service fails to start |
| K05 | Architecture | Other components that use owner data | Both | The gateway, web UI and GenAI service each have their own version of the owner fields | The field is missing from some responses, or erased by a UI edit |
| K06 | Product and Domain Knowledge | Business rules for owner details, especially phone numbers | Both | Decides what counts as invalid input, and which formats the new field accepts | The agent guesses the rules, or copies an existing flaw |
| K07 | Existing Implementation | Runtime configuration, including settings kept outside this repository | Both | Database setup and error settings depend on the active profile | Conclusions hold for tests but not for the running service |
| K08 | Engineering Standards and Practices | Coding, validation and mapping conventions | Both | Keeps a change consistent with nearby code | Inconsistent or needlessly complex changes |
| K09 | Engineering Standards and Practices | How to change the schema when a database already exists | Task B | A new column must reach existing MySQL databases as well as new ones | Owner requests fail after an upgrade |
| K10 | Build and Validation | How to build and test the service, and what the tests cover | Both | The agent must know which checks prove the change works | Passing tests are mistaken for proof, although no test covers owners |
| K11 | Engineering Workflows | Steps for submitting a fix or feature | Both | Issues, tests and pull requests have project-specific rules | Work is rejected, or coursework is submitted upstream |
| K12 | Tools and Automation | What CI checks automatically, and what it does not | Both | Shows which problems need a manual check | Database or cross-service problems go unnoticed |

## Coverage by Knowledge Area

| Knowledge Area | Items |
|---|---|
| Product and Domain Knowledge | K06 |
| Architecture | K05 |
| Technical Design | K01, K04 |
| Existing Implementation | K02, K03, K07 |
| Engineering Standards and Practices | K08, K09 |
| Build and Validation | K10 |
| Engineering Workflows | K11 |
| Tools and Automation | K12 |
