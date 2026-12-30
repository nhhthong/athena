---
name: defense
description: "Use for /defense, athena:defense, 'write the spec', 'write the PRD', 'write a GDD', 'game design document', 'what docs does this project need', 'write an RFC', 'design doc', 'write an ADR', 'write the README', 'runbook', 'API docs', 'write our hackathon submission', 'turn this into a doc', or after attack to write the version that survives it. By default writes the full set of technical documents a professional software company keeps, such as PRD or GDD, SRS, architecture, design, API, threat model, test plan, runbook, and traceability matrix. In each one, every claim has a source or a run behind it, every command has been run from a clean start or is marked as not run, and every attack finding has an answer."
disable-model-invocation: true
---

# Defense

Write the document that survives **attack**. Each claim in it stands because a source or a run supports it, and each finding from the attack report has an answer in it.

Files used below, with paths relative to this file:

- `references/technical-writing.md` and `references/unslop.md`: the writing rules. Read them before you draft.
- `references/document-sets.md`: the standard set of files for each kind of project, their sections, and the rules for all of them. Read it before you pick the files.
- `references/how.md` and `../attack/references/why.md`: how to explain how a system works and why it was built that way.
- `references/principle-minimize-reader-load.md`: the cold-reader test.
- `../attack/references/principle-explain-the-number.md` and `../attack/references/principle-prove-it-works.md`: checks for numbers and for commands.
- `../attack/references/research-rules.md`: safety rules for web pages and commands. Read it before you run anything.
- `../attack/references/source-filter.md` and `../attack/references/source-access.md`: which web pages can back a claim, and what to do when one is blocked.
- `../attack/references/mode-hackathon.md`: read it when the document is for a hackathon.

## 1. Restate

Restate the request per `../attack/references/in-your-own-words.md`: who will read the document, what they need to do or decide with it, and which type of document it is. Ask the user one question if the reader is unclear. If an attack report or a `think` file exists, take the mode, country, time left, and limits from its frame. Otherwise settle them per `../attack/references/frame.md`, but skip its routing. Ask one question that covers everything missing, such as the country, the platforms, and the store.

If the user did not ask for this skill by name and the request would write a full set, say how many files it would write, and wait for a yes.

Read the verdict of the attack report before you write a proposal such as a PRD, a GDD, a spec, an RFC, or a submission. A document that outsiders read, such as `README.md`, `SUBMISSION.md`, or `USER-GUIDE.md`, never shows the verdict, a finding id, or an untested premise. Those go into the internal file that step 4 names.

- **Kill**: stop. Say which finding killed it. Offer an ADR that records the decision, or the command that attacks the next `think` file. Go on only if the user says to, and then state the verdict at the top of each internal document.
- **Unproven**: go on, but state at the top of each internal document which top premises are untested. Put each one under open questions with its cheapest test.
- **Fix** or **ship**: go on.

## 2. Pick the files

By default, write the full standard set for what is being built, per `references/document-sets.md`. Do not ask which files to write. State the list in one line and start. If the user names specific documents, write only those.

Use the sections in the table. When the repository already has a template for this type, follow the template instead. Each type does one job from `references/technical-writing.md`. When content for a second job grows past one screen, move it to its own document and link to it.

| Type | File | Job | Required sections |
| --- | --- | --- | --- |
| PRD | `docs/PRD.md` | Explanation | Problem and its evidence, users and buyer, goals (`G-1`) with the number that shows success, non-goals, main user flows, scope of the first version, price and channel, legal and store constraints, risks, open questions |
| Game design document | `docs/GDD.md` | Reference | One-sentence pitch, target player and platform, evidence that players want it, goals (`G-1`) with the number that shows success, non-goals, design pillars, core loop, mechanics each with its rules and numbers, controls, progression and difficulty, content list for the first version, art and sound direction, monetization if any, channel, legal and store constraints such as age rating and paid random items, comparable games and how this one differs, what a playtest must show, risks, open questions |
| Architecture | `docs/ARCHITECTURE.md` | Explanation | Stakeholders and their concerns, C4 context, container, and component views each naming the concern it answers, external systems, main parts and what each owns, how data moves, main decisions with links to their ADRs, limits with their numbers, security and failure handling, risks |
| Spec (SRS) | `docs/SRS.md` | Reference | Purpose and scope, definitions, users and their environment, constraints and assumptions, external interfaces, numbered functional requirements each with its goal and a pass criterion in one sentence, quality requirements each with its goal and a number to meet, data and legal requirements, non-goals, open questions |
| RFC or design doc | `docs/rfc/<number>-<title>.md` | Explanation | Context, problem, proposal, alternatives and why each lost, risks, rollout, open questions |
| ADR | `docs/adr/<number>-<title>.md` | Explanation | Title, status, context, decision, consequences |
| README | `README.md` | How-to guide | What it is in one sentence, install, quick start with its expected output, usage, limits, and a link to the reference for configuration |
| Runbook | `docs/RUNBOOK.md` | How-to guide | Service targets, what is monitored and which alert fires when, backup and restore with the date of the last restore test, incident roles and escalation, then one procedure per alert or task: trigger, preconditions, numbered steps each with its expected result, rollback |
| API reference | `docs/API.md` and the schema file | Reference | One entry per endpoint or function, in the API's own order: input, output, errors, example |
| Hackathon submission | `docs/SUBMISSION.md` | Explanation | The problem and who has it, what the entry does, a demo script that fits the time limit, how the entry meets each judging criterion, how it uses the required technology, setup steps for the judges, and a checklist of every item to submit with its status and the deadline |
| Tutorial | `docs/tutorial-<title>.md` | Tutorial | What the reader will build, then steps that each show a visible result |

## 3. Gather

Work from the source material: the code, the existing documents, the user's notes, and the attack report if there is one. To explain how a system behaves, follow `references/how.md`. To explain why it was built a certain way, follow `../attack/references/why.md`.

Each fact in the document traces to where it came from. A web page has to pass `../attack/references/source-filter.md` for that kind of claim. If the page you need is blocked, tell the user per `../attack/references/source-access.md`, and leave the claim out or list it under open questions.

- A requirement traces to evidence of user need or to the user's own words.
- A constraint traces to a measured limit or a dated platform document.
- An alternative traces to a prototype, a competitor, or a comparison that you ran.
- A number keeps its run count, its range, and what bounds it, per `../attack/references/principle-explain-the-number.md`.

When a PRD, GDD, spec, RFC, or ADR proposes something new and no attack report exists, say so, and offer to run **attack** first.

## 4. Answer the attack

Every finding in the attack report gets an answer, tagged with its id. The answer goes into an internal document. When the set has no `RTM.md`, write the answers to `attack-<artifact-name>-answers.md` next to the attack report, and tell the user not to submit or publish that file.

A document cannot repair something already built. If a finding needs a change in the code or the entry, say so and leave it open until the change is made and checked.

- **Kill** (only when the user chose to go on): the document drops or narrows that part, and says so under non-goals or alternatives.
- **Fix**: a requirement, a design change, or an acceptance test that resolves it.
- **Note**: a line under risks or open questions.

The work is not done while any finding lacks an answer. When you write a single PRD, GDD, spec, or RFC that stays internal, end it with a table that maps each finding id to the section that answers it. If it will be published, put that table in the answers file. In a set with `docs/RTM.md`, its second table holds that map and names the file as well as the section.

## 5. Write and test

1. In a full set, write the files in the order of the table in `references/document-sets.md`, and finish with its "Check the set" list. Outline the required sections. Each heading states its point.
2. Draft per `references/technical-writing.md`, then clean the draft with `references/unslop.md`.
3. Run every command and code sample that `../attack/references/research-rules.md` allows from a clean start, such as a fresh clone or a new container, per `../attack/references/principle-prove-it-works.md`. Paste the real output wherever the document shows output, after you replace secrets, personal data, and internal host names with placeholders. Do not run the steps of a runbook against a live system. Rehearse them in a sandbox, or mark them "not run" in the document.
4. In a full set, run this step on the PRD or GDD, the SRS, the architecture, and the README, with one subagent that reads all four. Run the cold-reader test from `references/principle-minimize-reader-load.md`. Give the document to a fresh subagent that knows nothing else, together with the reader's task. Ask it to report every place where it got stuck, had to guess, or had to jump elsewhere to find an answer. Fix those places and run the test once more. When the tool has no subagents, reread the document as that reader, one step at a time, and note each jump and each term you had to hold in mind.

## Limits

Read, draft, and run safe commands in a sandbox without asking. Ask first before a command that deletes data, changes a live system, reaches another person, or costs money, and before you publish the document or submit an entry.

## Report

Save each document at the path the user gives. Otherwise use the path from the table, from the root of the repository, or from the folder of the source material when there is no repository. Never overwrite an existing file without showing the user what would change.

Start the reply with a table of files: the path, the type, who reads it, and its status. The status is **draft** with its count of open `TBD` items, or **not applicable** with the reason. Then list the **Proposed** values that the user should confirm first, and the `TBD` items that block the most work with who can supply each.

Then give the commands you ran and their results, the commands you did not run and why, the finding ids you answered, what the cold reader caught, and the open questions. Write the reply per `references/technical-writing.md`.
