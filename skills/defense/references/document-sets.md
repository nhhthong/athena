# Document sets

By default, write the full set for the kind of project, the way a professional software company documents a product. Do not ask the user to choose. Write a smaller set only when the user names the files or asks for less.

The user's own company standard wins over this file. If the repository has templates, names, or folders for these documents, use those.

## The standard set

Every SaaS, web app, mobile app, game, desktop app, and internal system gets these files, in this order, because each one builds on the ones before it.

| # | File | Document | Structured after |
| --- | --- | --- | --- |
| 1 | `docs/PRD.md` | Product requirements document | Industry practice, no formal standard |
| 2 | `docs/PROJECT-PLAN.md` | Milestones, roles, and risk register | Industry practice, no formal standard |
| 3 | `docs/SRS.md` | Software requirements specification | ISO/IEC/IEEE 29148:2018, with quality requirements grouped per ISO/IEC 25010:2023 |
| 4 | `docs/ARCHITECTURE.md` | Architecture description | ISO/IEC/IEEE 42010:2022, with C4 views |
| 5 | `docs/adr/<number>-<title>.md` | Architecture decision records | Industry practice, no formal standard |
| 6 | `docs/THREAT-MODEL.md` | Security and threat model | STRIDE, with controls from OWASP ASVS 5.0.0 for web and API, and OWASP MASVS for a mobile client |
| 7 | `docs/SDD.md` | Software design description | IEEE 1016-2009, which IEEE lists as inactive but is still a common outline |
| 8 | `docs/DATA-MODEL.md` | Data model and dictionary | Industry practice, no formal standard |
| 9 | `docs/API.md` and the schema file | API specification | OpenAPI in `docs/openapi.yaml` for HTTP. For GraphQL, gRPC, or events, the native schema of that technology. |
| 10 | `docs/UI-SPEC.md` | Interface specification | WCAG 2.2 for accessibility |
| 11 | `docs/TEST-PLAN.md` | Test plan | ISO/IEC/IEEE 29119-3:2021 |
| 12 | `docs/TEST-CASES.md` | Test case specification | ISO/IEC/IEEE 29119-3:2021 |
| 13 | `docs/DEPLOYMENT.md` | Deployment and release guide | Industry practice, no formal standard |
| 14 | `docs/RUNBOOK.md` | Operations runbook | Industry practice, no formal standard |
| 15 | `docs/USER-GUIDE.md` | User guide | ISO/IEC/IEEE 26514:2022 |
| 16 | The added files from the next table | Written here, before the traceability matrix | See the next table |
| 17 | `docs/RTM.md` | Requirements traceability matrix | The traceability that ISO/IEC/IEEE 29148:2018 asks for |
| 18 | `README.md` | Entry point for developers | Industry practice, no formal standard |
| 19 | `CHANGELOG.md` | What changed in each release | Industry practice, no formal standard |
| 20 | `docs/INDEX.md` | List of all documents with their status | Industry practice, no formal standard |

When a later file changes an earlier one, such as a control from the threat model that adds a requirement, go back once and update the earlier file.

## Changes by kind of project

| Kind | Change to the standard set |
| --- | --- |
| Game | `docs/GDD.md` replaces `docs/PRD.md`. Add `docs/ASSET-LIST.md`. Add `docs/ECONOMY.md` if it has a currency or purchases that a player can repeat. A one-time unlock stays in the GDD. |
| Mobile app, a game in an app store, or a plugin sold in a marketplace | Add `docs/STORE-SUBMISSION.md` and `docs/PRIVACY.md`. |
| Handles personal data | Add `docs/PRIVACY.md`. |
| Has an AI model at its core | Add `docs/EVALUATION.md`. |
| Free library, CLI, or developer plugin that handles no customer data | Write only `README.md`, `docs/SRS.md`, `docs/ARCHITECTURE.md`, `docs/adr/`, `docs/API.md`, `docs/TEST-PLAN.md`, and `docs/INDEX.md`. |
| Hackathon entry | Write only `README.md`, `docs/SUBMISSION.md`, and `docs/ARCHITECTURE.md`, because the judges read nothing else in the time they have. Add a one-page `docs/GDD.md` for a game. Write the standard set only if the user asks. |

A plugin that people pay for, or that reads customer data, gets the standard set. "Write only" wins over "Add", with one exception: personal data always adds `docs/PRIVACY.md`.

Skip a file only when its subject does not exist in the project, such as `API.md` for an app with no API. List it in `INDEX.md` as "not applicable" with the reason. Missing information is not a reason to skip a file.

## Rules for every file

- **Control block.** Leave it out of `README.md`, `CHANGELOG.md`, `SUBMISSION.md`, and schema files, and track those in `INDEX.md` or in your reply. Start every other file with a table: document title, project, version, status, date, and change history. Name the owner and the approver of every file once, in `INDEX.md`. A new file is version 0.1 with the status **Draft**. Only the user can mark one **Approved**.
- **Propose design choices.** A design choice is something the team decides, such as a grid size, a lose rule, a frame rate target, or a response time. Do not leave it as `TBD`. Pick a sensible value, mark it **Proposed**, and give the reason in one line, such as a comparable product or a platform guideline. Only the user can confirm it. When a whole table or section is proposed, mark its heading once instead of every value. A game design document with empty mechanics is not finished.
- **Do not invent facts.** A fact is something that is true or not, such as a user count, a law, a name, a date, or a measured result. When one is missing, write `TBD`, what is needed, and who can supply it. A professional document with a visible gap is correct. One with an invented figure, name, or date is not.
- **Planned or real.** Before the code exists, the README, deployment guide, runbook, user guide, and API describe a plan. Say so in the control block, or in the first line of a file without one, and mark their commands "not run".
- **Ids.** Number goals `G-1`, functional requirements `FR-1`, quality requirements `NFR-1`, threats `T-1`, risks `R-1`, and test cases `TC-1`. Never reuse an id.
- **One home per fact.** State it in one file and link to it from the others.
- **No claim of conformance.** Write "structured after ISO/IEC/IEEE 29148:2018", never "compliant with" or "certified". These standards are paid texts, and conformance needs a check against the full text.

## Sections

Sections for the PRD, GDD, SRS, architecture, ADR, README, runbook, API reference, and submission are in the table in `SKILL.md`.

- **`SDD.md`**: design overview, each component with its duty, interface, data, and dependencies, the main sequences as diagrams, algorithms that are not obvious, state and concurrency, error handling, and configuration. For a game, add the engine and version, the frame time and memory budget per device, save data, networking, and the content pipeline.
- **`DATA-MODEL.md`**: an entity diagram, each entity with its fields, types, constraints, and indexes, how long data is kept, who can read it, which fields are personal data, and how the schema is migrated.
- **`UI-SPEC.md`**: the screen list, the navigation map, each screen with its purpose, elements, and its empty, loading, and error states, the design tokens, and the accessibility checks.
- **`THREAT-MODEL.md`**: assets, trust boundaries on a data flow diagram, threats by STRIDE category, the likelihood and impact of each, the control that answers it, and the risk that remains.
- **`TEST-PLAN.md`**: scope, what is out of scope, test levels and types, environments and data, entry and exit criteria, roles, schedule, and risks. For a game, add the playtest plan.
- **`TEST-CASES.md`**: each case with its id, the requirement it covers, preconditions, steps, expected result, and priority. Every `FR` and `NFR` has at least one. The SRS holds the pass criterion, and this file holds the steps and links back to it.
- **`DEPLOYMENT.md`**: environments, prerequisites, configuration and where secrets are stored without their values, release steps, checks after release, and rollback.
- **`USER-GUIDE.md`**: who it is for, getting started, one section per task, problems and their fixes, and where to get help.
- **`PROJECT-PLAN.md`**: scope, milestones with exit criteria, roles, dependencies, the risk register with an owner and a response for each risk, and the definition of done. Take dates only from the user.
- **`RTM.md`**: two tables. The first has one row per requirement: its goal, the source of the need, the design section, the test cases, and the status. The second has one row per attack finding: its id, its grade, the answer, and the file and section that hold it, including findings answered by a risk, a non-goal, or a change to the build. List each requirement that lacks a test and each test that lacks a requirement.
- **`INDEX.md`**: every file in the set with its reader, owner, approver, version, status, and its counts of open `TBD` and **Proposed** items, plus the files that are not applicable and why.
- **`ASSET-LIST.md`**: each art, sound, animation, and text asset with its format, source, license, and status.
- **`ECONOMY.md`**: each currency, where it comes from and where it is spent, prices, progression speed with the arithmetic, and the rules on paid random items in the target country.
- **`STORE-SUBMISSION.md`**: everything the store asks for before release. The listing text and images, category, age rating answers, target age group, ads declaration, in-app purchases, privacy policy link, account deletion path, a test account or access steps for the reviewer, and each kind of data the app and its SDKs collect with the answer it leads to on the privacy form. Take the questions from the store's current pages, and mark each one ready or missing.
- **`CHANGELOG.md`**: one entry per release, newest first, with its date and what was added, changed, fixed, and removed. Before the first release it holds only an "Unreleased" heading.
- **`PRIVACY.md`**: a statement that the product collects nothing, if that is true and checked. Otherwise, each kind of personal data, its purpose and legal basis in the target country, where it is stored and sent, how long it is kept, how a user can get or delete it, and the filings required. This is research for a lawyer to check, not legal advice.
- **`EVALUATION.md`**: the task, the test cases and where they came from, the pass mark, the results with the model version and date, and the known failures.

## Check the set

Before you report, check these across the files that this set contains, and fix what fails. Skip a check whose files are not in the set:

1. Every goal has a requirement, every requirement has a test case, and `RTM.md` shows both.
2. Names, numbers, and ids match between files, and every link between them opens.
3. `INDEX.md` gives the number of `TBD` and **Proposed** markers in each file, and it matches `grep -ow TBD <file> | wc -l` and `grep -o '\*\*Proposed\*\*' <file> | wc -l`. Use each marker only where something is open. A marked heading counts once.
4. Every attack finding has its answer in the second table of `RTM.md`, or in the answers file when there is no `RTM.md`.
5. No document for outsiders shows a finding id, a verdict, or an untested premise.
