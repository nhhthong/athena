---
name: defense
description: "Use for /defense, athena:defense, 'write the spec', 'write the PRD', 'write a GDD', 'write an RFC', 'design doc', 'write an ADR', 'write the README', 'runbook', 'API docs', 'what docs does this project need', 'write our hackathon submission', or after attack to write the version that survives it. By default writes the full document set a professional software company keeps. Every claim has a source or a run behind it, and every attack finding has an answer."
disable-model-invocation: true
---

# Defense

Write the documents that survive **attack**. Each claim stands because a source or a run supports it, and each finding has an answer.

Read `../attack/references/evidence-rules.md` and `references/technical-writing.md` first. Read the other files only when a step names them.

## 1. Restate

Say who will read the documents and what they need to do or decide. Take the frame from the attack report or the `think` file. Without one, settle it per `../attack/references/frame.md` but skip its routing. Ask one question that covers everything missing, such as the country and the platforms.

If the user did not ask for this skill by name, say how many files it would write and wait for a yes.

If an attack report exists, read its verdict before you write a proposal:

- **Kill**: stop. Name the finding, and offer an ADR that records the decision or the command that attacks the next idea. Go on only if the user says to.
- **Unproven**: go on. State the untested premises at the top of each internal document, each with its cheapest test.
- **Fix** or **ship**: go on.

If no attack report exists for something new, say so and offer to run **attack** first.

## 2. Pick the files

- **The user named a document**: write only that one.
- **Otherwise**: write the full set in `references/document-sets.md`. Do not ask which files. Say the list in one line and start.

Get the required sections of each document from its row in `references/sections.md`. For one document, search for its row instead of reading the file, such as `grep '^| PRD'` on the full path. For a full set, read the file. A template in the repository wins over the row.

## 3. Gather

Work from the code, the existing documents, the user's notes, and the attack report. Look up public facts, such as comparable products and store rules, before you write `TBD`. Do the access check in `../attack/references/access.md` first, and use at most 30 searches. To explain how a system works, explore the code first, and describe its parts, how data moves, and where a change would start. To explain why, quote the commits, issues, and notes that record the reason.

- A requirement traces to evidence of need or to the user's own words.
- A constraint traces to a measured limit or an official page.
- An alternative traces to a prototype, a rival, or a comparison you ran.
- A **fact** you do not have, such as a user count, a law, a name, or a date, is `TBD`, with who can supply it. Never invent one.
- A **design choice** nobody has made, such as a grid size, a lose rule, or a response time, is not `TBD`. Pick a sensible value, mark it **Proposed**, and give the reason. Mark a whole table or section once in its heading. Only the user can confirm it.

## 4. Answer the attack

Every finding gets an answer, tagged with its id, in an internal document.

- **Kill**, if the user chose to go on: cut or narrow that part under non-goals.
- **Fix**: a requirement, a design change, or an acceptance test. If the fault is in something already built, a document cannot repair it. Leave it open until the change is made and checked.
- **Note**: a risk or an open question.

The map from finding to answer goes into `docs/RTM.md`. A set without that file gets `attack-<name>-answers.md` next to the attack report instead. Tell the user not to publish it.

A document for outsiders, such as a README, a submission, or a user guide, never shows a finding id, a verdict, or an untested premise. In a hackathon set or a public repository, every document is for outsiders.

## 5. Write and test

1. Draft per `references/technical-writing.md`. Then clean the draft with `references/unslop.md`.
2. Run every command and code sample that the evidence rules allow, from a clean start such as a new container. Paste the real output. Never run a runbook against a live system. Rehearse it in a sandbox, or mark it "not run".
3. Give the PRD or GDD, the SRS, the architecture, and the README, or the single document, to one fresh subagent with the reader's task and nothing else. Ask where it got stuck, had to guess, or had to jump elsewhere. Fix those places. Without subagents, reread it as that reader.

Ask before you overwrite a file, publish a document, or submit an entry.

## Report

Save each file at the path its row gives, from the root of the repository or the folder of the source material.

Start with a table of files: path, reader, and status, which is **draft** or **not applicable** with the reason. Then list the **Proposed** values to confirm first, the `TBD` items that block the most work, the commands you ran and did not run, the findings you answered, and what the fresh reader caught.
