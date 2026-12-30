# Sections

One row per document. Search for the row you need.

| Document | File | Structured after | Required sections |
| --- | --- | --- | --- |
| PRD | `docs/PRD.md` | | Problem with its evidence, users and buyer, goals each with the number that shows success, non-goals, main user flows, scope of the first version, price and channel, legal and store constraints, risks, open questions |
| GDD | `docs/GDD.md` | | One-sentence pitch, player and platform, evidence that players want it, goals each with a number, non-goals, design pillars, core loop, mechanics each with rules and numbers, controls, progression and difficulty, content of the first version, art and sound, monetization, channel, legal and store constraints such as age rating and paid random items, comparable games, what a playtest must show, risks, open questions |
| PROJECT-PLAN | `docs/PROJECT-PLAN.md` | | Scope, milestones with exit criteria, roles, dependencies, risks each with an owner and a response, definition of done. Dates come only from the user. |
| SRS | `docs/SRS.md` | ISO/IEC/IEEE 29148:2018 and ISO/IEC 25010:2023 | Purpose and scope, definitions, users and environment, constraints and assumptions, external interfaces, functional requirements each with its goal and a one-sentence pass criterion, quality requirements each with its goal and a number, data and legal requirements, non-goals, open questions |
| ARCHITECTURE | `docs/ARCHITECTURE.md` | ISO/IEC/IEEE 42010:2022 and C4 | Stakeholders and their concerns, context, container, and component views each naming the concern it answers, how data moves, decisions with links to ADRs, limits with numbers, security and failure handling, risks |
| ADR | `docs/adr/<number>-<title>.md` | | Title, status, context, decision, alternatives, consequences |
| RFC | `docs/rfc/<number>-<title>.md` | | Context, problem, proposal, alternatives and why each lost, risks, rollout, open questions |
| THREAT-MODEL | `docs/THREAT-MODEL.md` | STRIDE, OWASP ASVS 5.0.0 for web and API, OWASP MASVS for mobile | Assets, trust boundaries on a data flow diagram, threats by category with likelihood and impact, the control for each, remaining risk |
| SDD | `docs/SDD.md` | IEEE 1016-2009, inactive but still a common outline | Each component with its duty, interface, data, and dependencies, main sequences, algorithms that are not obvious, state and concurrency, error handling, configuration. For a game: engine and version, frame time and memory budget, save data, networking, content pipeline. |
| DATA-MODEL | `docs/DATA-MODEL.md` | | Entity diagram, each entity with fields, types, constraints, and indexes, how long data is kept, who can read it, which fields are personal, migration |
| API | `docs/API.md` and the schema file | OpenAPI in `docs/openapi.yaml` for HTTP, or the native schema for GraphQL, gRPC, or events | Authentication, then each endpoint or function with input, output, errors, and an example, limits, versioning |
| UI-SPEC | `docs/UI-SPEC.md` | WCAG 2.2 | Screen list, navigation map, each screen with its purpose, elements, and empty, loading, and error states, design tokens, accessibility checks |
| TEST-PLAN | `docs/TEST-PLAN.md` | ISO/IEC/IEEE 29119-3:2021 | Scope and what is out of it, test levels and types, environments and data, entry and exit criteria, roles, schedule, risks. For a game: the playtest plan. |
| TEST-CASES | `docs/TEST-CASES.md` | ISO/IEC/IEEE 29119-3:2021 | Each case with the requirement it covers, preconditions, steps, expected result, and priority. At least one for every requirement. |
| DEPLOYMENT | `docs/DEPLOYMENT.md` | | Environments, prerequisites, configuration, where secrets live without their values, release steps, checks after release, rollback |
| RUNBOOK | `docs/RUNBOOK.md` | | Service targets, what is monitored and which alert fires when, backup and restore with the last restore test, incident roles and escalation, then each procedure with trigger, preconditions, steps with expected results, and rollback |
| USER-GUIDE | `docs/USER-GUIDE.md` | ISO/IEC/IEEE 26514:2022 | Who it is for, getting started, one section per task, problems and their fixes, where to get help |
| ASSET-LIST | `docs/ASSET-LIST.md` | | Each art, sound, animation, and text asset with format, source, license, and status |
| ECONOMY | `docs/ECONOMY.md` | | Each currency with where it comes from and goes, prices, progression speed with the arithmetic, rules on paid random items |
| STORE-SUBMISSION | `docs/STORE-SUBMISSION.md` | The store's current pages | Listing text and images, category, age rating answers, target age, ads declaration, purchases, privacy policy link, account deletion, access for the reviewer, each kind of data collected by the app and its SDKs. Mark each ready or missing. |
| PRIVACY | `docs/PRIVACY.md` | The law of the target country | Each kind of personal data with its purpose, legal basis, storage, transfers, and retention, how a user gets or deletes it, filings required. If nothing is collected, say so after you check. Research for a lawyer, not legal advice. |
| EVALUATION | `docs/EVALUATION.md` | | Task, test cases and their origin, pass mark, results with model version and date, known failures |
| RTM | `docs/RTM.md` | ISO/IEC/IEEE 29148:2018 | One row per requirement with its goal, the source of the need, design section, test cases, and status. A second table with one row per attack finding: id, grade, answer, and where it is. Then what lacks a test or a requirement. |
| README | `README.md` | | What it is in one sentence, install, quick start with its output, usage, limits, link to the configuration reference |
| CHANGELOG | `CHANGELOG.md` | | One entry per release, newest first: date, added, changed, fixed, removed |
| INDEX | `docs/INDEX.md` | | Every file with its reader, owner, approver, version, status, and counts of open `TBD` and **Proposed**, then what is not applicable and why |
| SUBMISSION | `docs/SUBMISSION.md` | The event's rules | The reader is a judge with a few minutes. The problem and who has it, what the entry does, a demo script within the time limit, how it meets each criterion, how it uses the required technology, setup steps, every item to submit with its status |
| TUTORIAL | `docs/tutorial-<title>.md` | | What the reader will build, then steps that each show a visible result |
