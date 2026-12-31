---
name: think
description: "Use for /think, athena:think, 'find me a product idea', 'what should I build', 'ideas for this hackathon', 'what problem is worth solving', or before you have a spec to attack. Scans launch boards, revenue data, and real complaints, checks the law or the event rules, ranks ideas by evidence, and hands the best ones to attack."
disable-model-invocation: true
---

# Think

Find product ideas that real evidence supports. Hand the best ones to **attack**. Do not build anything.

Read `../attack/references/frame.md` and `../attack/references/evidence-rules.md` first. Read the other files only when a step names them.

## 1. Frame

If the user did not ask for this skill by name, say what it would do and wait for a yes.

Settle the frame, and read the mode file it names. Read a brief in full and list its requirements as constraints. In your own words, say what the user is looking for and for whom. If the area has no standard name, use `../attack/references/reframe.md` to find the words that practitioners search with.

## 2. Scan

Do the access check in `../attack/references/access.md`. The budget is at most 60 searches in all. For a hackathon, read the event rules yourself first and make the checklist.

Start Market and Pain at once, each in its own subagent. When both finish, start Law with their top problem areas.

| Scan | Guide |
| --- | --- |
| Market | `references/scan-market.md`. For a hackathon, skip its rules section except the past winners. |
| Pain | `references/scan-pain.md` |
| Law | `references/scan-law.md`. For a hackathon entry that will not be sold, only its short check. |

Each brief holds the frame, the constraints or the hackathon checklist, the access result, the scan's share of the searches, the full paths of its guide and of `../attack/references/evidence-rules.md`, the full path of its result file, and this text:

> Follow the guide and the evidence rules, and read no other file of this skill unless they name it. Keep the exact words and numbers. Stop when three more searches add nothing or when your searches are used up, and say where you stopped. Write the full result to the result file. Return the path, the main results with their links, and the blocked sources.

The result file is `think-<topic>.<scan>.md`. If a subagent cannot write files, save what it returns there yourself.

Without subagents, run Market, Pain, and Law in that order yourself. Write each result to its result file, and keep three lines of it in mind.

## 3. Turn evidence into ideas

1. Group the complaints that describe one problem. Count people, not posts.
2. For each group, write one idea: who has the problem, what the product does, and the smallest version that proves it works. Attach the evidence.
3. Drop an idea that breaks a constraint or fails a gate of its mode. For an internal tool, the gate is the team's own account of the problem. If a gate fails and a source that matters for it was blocked, list the idea under Unknowns instead. If a gate needs a limit the user did not give, mark it unknown and keep the idea.

## 4. Rank

Score each line from 1 to 5, with the reason and the source. Higher is always better for the idea. Pain, Payment, and Gap use this scale:

| Score | Evidence |
| --- | --- |
| 1 | It points against the idea. |
| 2 | You searched and found nothing. |
| 3 | Only one source supports the idea, or good sources disagree. |
| 4 | Two independent sources support it. |
| 5 | Three or more independent sources support it. |

The two fit lines use 5 for a full match, 3 for a match after a cut, and 1 for a poor match. Use 2 and 4 for cases in between.

- **Pain**: how many people, how often, and at what cost.
- **Payment**: proof that people pay for this or something near it. For a free product, proof that they adopt it.
- **Gap**: how badly existing products cover it, from their reviews.
- **Fit to limits**: how well it matches the time, team, budget, and stack.
- **Fit to judging**: for a hackathon only, how well it scores on each criterion.
- **Legal risk**: 5 means no rule applies, 4 means the rules need little work, 3 means they need real work, 2 means the product needs a license that the team can get in time, and 1 means it needs a license that may not come in time.

When a source was blocked or a limit is unknown, write "unknown". Count it as 1 at the low end and 5 at the high end, show the total as a range, and sort by the low end. The mode file says which lines count. For an internal tool, count Pain, Gap, and Fit to limits.

## 5. Hand off

Write each of the top three to its own file, `think-<topic>-1.md` to `-3.md`, so that it works alone in a new session:

- The frame and the constraints. For a hackathon, the full rules checklist with the weights and the deadline.
- A one-paragraph pitch, and the smallest version.
- The premises, the most important first.
- The evidence, the legal flags, and the unknowns, with links and dates.

Write fewer when fewer are left. When none are left, say what was dropped and the cheapest step that would change that.

## Report

Save it as `think-<topic>.md`. Write it per `../defense/references/technical-writing.md`, with the top idea first.

- The frame, with guesses marked.
- The ranked table, with any gate that is not proven here.
- A short pitch for each of the top three, with its file.
- The hackathon rules, or the legal flags. This is research, not legal advice.
- What was dropped and why, and what is unknown with the cheapest test for each.
- The blocked sources with what would open them, and the rejected ones.
- **Next**: the exact command that attacks the first idea.
