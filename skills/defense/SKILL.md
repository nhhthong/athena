---
name: defense
description: "Use for /defense, athena:defense, 'write the spec', 'write an RFC', 'design doc', 'write an ADR', 'write the README', 'runbook', 'API docs', 'turn this into a doc', or after attack to write the version that survives it. Writes a standard technical document in which every claim has a source or a run behind it, every command has been run from a clean start, and every attack finding has an answer."
disable-model-invocation: true
---

# Defense

Write the document that survives **attack**. Each claim in it stands because a source or a run supports it, and each finding from the attack report has an answer in it.

The writing rules live in `references/writing.md` next to this file. Read them before you draft.

## 1. Restate

Write in two or three sentences who will read the document, what they need to do or decide with it, and which type of document it is. Ask the user one question if the reader is unclear.

## 2. Pick the type

Use the sections in the table. When the repository already has a template for this type, follow the template instead. A document that has to do two jobs, such as teaching and reference, becomes two documents that link to each other.

| Type | Job | Required sections |
| --- | --- | --- |
| Spec | Reference | Problem, users, goals, non-goals, numbered requirements each with an acceptance test, constraints, open questions |
| RFC or design doc | Explanation | Context, problem, proposal, alternatives and why each lost, risks, rollout, open questions |
| ADR | Explanation | Title, status, context, decision, consequences |
| README | How-to and reference | What it is in one sentence, install, quick start with its expected output, usage, configuration, limits |
| Runbook | How-to | Trigger, preconditions, numbered steps each with its expected result, rollback, escalation |
| API reference | Reference | One entry per endpoint or function, in the API's own order: input, output, errors, example |
| Tutorial | Teaching | What the reader will build, then steps that each show a visible result |

## 3. Gather

Work from the source material: the code, the existing documents, the user's notes, and the attack report if there is one. To explain how a system behaves, run it or trace the code path. To explain why it was built a certain way, read the commits, pull requests, and design notes, and quote their authors.

Each fact in the document traces to where it came from.

- A requirement traces to evidence of user need or to the user's own words.
- A constraint traces to a measured limit or a dated platform document.
- An alternative traces to a prototype, a competitor, or a comparison that you ran.
- A number keeps its run count, its range, and what bounds it, checked with `../attack/angles/numbers.md`.

When a spec, RFC, or ADR proposes something new and no attack report exists, say so, and offer to run **attack** first.

## 4. Answer the attack

Every finding in the attack report gets an answer in the document, tagged with its id.

- **Kill**: the document drops or narrows that part, and says so under non-goals or alternatives.
- **Fix**: a requirement, a design change, or an acceptance test that resolves it.
- **Note**: a line under risks or open questions.

The document is not done while any finding lacks an answer. A spec or RFC ends with a table that maps each finding id to the section that answers it.

## 5. Write and test

1. Outline the required sections. Each heading states its point.
2. Draft by `references/writing.md`.
3. Run every command and code sample in the document from a clean start, such as a fresh clone or a new container. Paste the real output wherever the document shows output.
4. Give the document to a fresh subagent that knows nothing else, together with the reader's task. Ask it to report every place where it got stuck or had to guess. Fix those places and run the test once more. When the tool has no subagents, reread the document as that reader would, one step at a time.

## Report

Save the document at the path the user gives, or next to the source material.

Reply with the path, the type, the commands you ran and their results, the finding ids you answered, what the fresh reader caught, and the open questions. Write the reply by `references/writing.md`.
