# Document sets

Write the full set for the kind of project. The company's own templates, names, and folders win over this file.

## Standard set

For a SaaS, a web, mobile, or desktop app, a game, a paid plugin, or an internal system. Write in this order, because later files build on earlier ones. When a later file changes an earlier one, go back once and update it.

1. `docs/PRD.md`
2. `docs/PROJECT-PLAN.md`
3. `docs/SRS.md`
4. `docs/ARCHITECTURE.md`
5. `docs/adr/<number>-<title>.md`, one for each decision that is expensive to reverse
6. `docs/THREAT-MODEL.md`
7. `docs/SDD.md`
8. `docs/DATA-MODEL.md`
9. `docs/API.md` and the schema file
10. `docs/UI-SPEC.md`
11. `docs/TEST-PLAN.md`
12. `docs/TEST-CASES.md`
13. `docs/DEPLOYMENT.md`
14. `docs/RUNBOOK.md`
15. `docs/USER-GUIDE.md`
16. The added files below
17. `docs/RTM.md`
18. `README.md`
19. `CHANGELOG.md`
20. `docs/INDEX.md`

| Kind | Change |
| --- | --- |
| Game | `docs/GDD.md` replaces the PRD. Add `docs/ASSET-LIST.md`, and `docs/ECONOMY.md` if it has a currency or purchases that repeat. |
| Sold in an app store or a marketplace | Add `docs/STORE-SUBMISSION.md` and `docs/PRIVACY.md`. |
| Handles personal data | Add `docs/PRIVACY.md`, also to the short sets below. |
| Has an AI model at its core | Add `docs/EVALUATION.md`. |
| Free library, CLI, or developer plugin with no customer data | Only README, SRS, architecture, ADRs, API, test plan, and index. List the goals in the SRS. |
| Hackathon entry | Only README, `docs/SUBMISSION.md`, and architecture, because the judges read nothing else. Add a one-page GDD for a game. |

Skip a file only when its subject does not exist, such as the API of an app without one. List it in the index as not applicable. Missing information is not a reason to skip it.

## Rules for every file

- **Control block**: title, project, version, status, date, and change history, at the top. A new file is version 0.1, **Draft**. Only the user can mark it **Approved**. Leave the block out of the README, changelog, submission, and schema files.
- **Plan or real**: before the code exists, say at the top that the file describes a plan.
- **Ids**: `G-1` goals, `FR-1` functional and `NFR-1` quality requirements, `T-1` threats, `R-1` risks, `TC-1` test cases. Never reuse one.
- **One home per fact**: state it once and link to it.
- **Standards**: write "structured after ISO/IEC/IEEE 29148:2018", never "compliant with".

## Check the set

Fix what fails. Skip a check whose files are not in the set.

1. Every goal has a requirement, every requirement has a test case, and the RTM shows both.
2. Names, numbers, and ids match between files, and every link opens.
3. For every other file, the counts in the index match `grep -ow TBD <file> | wc -l` and `grep -o '\*\*Proposed\*\*' <file> | wc -l`.
4. Every attack finding has its answer.
5. No document for outsiders shows a finding id, a verdict, or an untested premise.
