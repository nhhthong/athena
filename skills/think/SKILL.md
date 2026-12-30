---
name: think
description: "Use for /think, athena:think, 'find me a product idea', 'what should I build', 'ideas for this hackathon', 'what problem is worth solving', or before you have a spec to attack. Sends parallel subagents to scan launch boards and revenue data, collect real complaints from the internet, and check the law where you plan to publish, plus the rules when the target is a hackathon. Ranks ideas by evidence and hands the best ones to attack."
disable-model-invocation: true
---

# Think

Find product ideas that real evidence supports. An idea makes the list only when it passes every gate of its mode, with a source for each. A gate that rests only on evidence from another country or another kind of user is marked as not proven here. Hand the best ideas to the **attack** skill. Do not build anything.

If the user did not ask for this skill by name, say what it would do and how many searches it may use, and wait for a yes.

Files used below:

- Scan guides: `references/scan-*.md` next to this file.
- Frame and modes: `../attack/references/frame.md`, `../attack/references/mode-hackathon.md`, and `../attack/references/mode-product.md`.
- Safety and sources: `../attack/references/research-rules.md`, `../attack/references/source-filter.md`, and `../attack/references/source-access.md`. Read them before you search.
- Method references: `../attack/references/in-your-own-words.md`, `../attack/references/reframe.md`, and `../attack/references/principle-explain-the-number.md`.
- Writing rules: `../defense/references/technical-writing.md` and `../defense/references/unslop.md`.

## 1. Frame

Settle the mode, input, country, time left, and limits per `../attack/references/frame.md`, and read the mode file it names. If the user already has a proposal, that file sends them to **attack**.

If the input is a brief, read all of it before you search. List its requirements as constraints. Every scan and every idea has to respect them.

Then restate what the user is looking for per `../attack/references/in-your-own-words.md`, in two or three sentences. Add who it is for, or "open".

For an internal tool, collect the team's account, tickets, or logs before you search. They are the main evidence.

If the area has no standard name yet, run `../attack/references/reframe.md` first, so the scans search with the terms that practitioners use.

## 2. Check access, then fan out

Run the check in `../attack/references/source-access.md` on the sources that the scans need. Tell the user which ones are blocked and what would open them, before you start a scan.

Work in two waves, with each scan in its own subagent. Start Market and Pain at once. When both finish, start Law with their top problem areas. For a hackathon, read the event rules yourself before the first wave, and put the checklist in every brief. The Market scan then skips that section of its guide, except the past winners. Use the Agent tool in Claude Code, or the tool's own subagent feature elsewhere.

| Scan | Guide | Covers |
| --- | --- | --- |
| Market | `references/scan-market.md` | Launch boards, verified revenue, search and app charts. For a hackathon, also the winners of earlier rounds. |
| Pain | `references/scan-pain.md` | Complaints and workarounds across forums, Reddit, reviews, issue trackers, and job posts. |
| Law | `references/scan-law.md` | The rules that apply in the target country to the kinds of product the other scans point to. For a hackathon entry that the user will not sell or publish, run only the short check in the guide. |

Each brief holds the frame and its limits, the constraints from the user's brief, the access result and key variable names from the check above, the share of the search budget, the path of its guide, the path of `../attack/references/research-rules.md`, and the instructions below. The Law brief also holds the top problem areas from Market and Pain. Every brief ends with these instructions:

> Follow the guide to the end. Back every item with a link and the date you opened it, or mark it as your inference. Report nothing you did not open. Run each page through the source filter, and list the pages you rejected with the reason. List blocked sources apart from searches that found nothing. Keep the user's words and numbers exact.

Each scan stops when three more searches add nothing new, or when its share of the search budget is used, and reports where it stopped.

When the tool has no subagents, run the scans yourself in this order: Market, Pain, Law. Write each result to `think-<topic>.<scan>.md` before you start the next, and keep only a three-line summary of it in your working notes.

## 3. Turn evidence into ideas

1. Group the pain points that describe the same problem. Count separate people, not posts.
2. For each group, write one idea: who has the problem, what the product does about it, and the smallest version that proves it works.
3. Attach the evidence. Check every count and revenue figure per `../attack/references/principle-explain-the-number.md`.
4. Apply the gates under "what stays on the list" in the mode file. For an internal tool, the gate is an account of the problem from the team itself. An idea that breaks a constraint from the brief is dropped in every mode. When a gate is not met and a source that matters for it was blocked, list the idea under Unknowns, not under Dropped.
5. For a hackathon, map each idea that is left to the judging criteria and the required technology.

## 4. Rank

Score each idea that passed the gates from 1 to 5 on each line, and give the reason and the source for each score. A 1 means the evidence points against the idea, a 3 means it is mixed or thin, and a 5 means several independent sources support it. Use 2 and 4 for what falls between. When the sources for a line were blocked, or the user did not give the limits it depends on, write "unknown" and give no score. Then show the total as a range: count each unknown line as 1 at the low end and as 5 at the high end. Sort by the low end, so that missing evidence never beats real evidence.

- **Pain**: how many people, how often, and how much it costs them.
- **Payment**: proof that people pay for this or something near it.
- **Gap**: how well the existing products cover it, from their reviews and complaints.
- **Fit to limits**: how well it matches the user's time, team, budget, and stack.
- **Fit to judging**: for a hackathon only, how well it scores on each judging criterion and uses the required technology. Leave this line out otherwise.
- **Legal risk**: from the law scan. A 5 means no rule found applies, a 3 means the rules need real work, and a 2 means a license or approval that the user can get in time. An idea that is sold or published and needs one they cannot get does not reach this step.

Leave out the score of any line that the mode file treats as a note. Sort the way the mode file says. For an internal tool, add **Pain**, **Gap**, and **Fit to limits**. Show the scores, so that the user can weigh them differently.

## 5. Hand off

Write each of the top three ideas to its own file in the current folder: `think-<topic>-1.md`, `think-<topic>-2.md`, and `think-<topic>-3.md`. Write fewer when fewer ideas passed. When none passed, write no handoff file. Report what was dropped, what is unknown, and the cheapest step that would change that, such as opening a blocked source or a wider area. Each file works alone in a new session, so it holds:

- **Frame**: mode, input, country, time left, limits, and users.
- **Constraints**: the requirements from the brief. For a hackathon, the full rules checklist with links, including the criteria with their weights and the deadline with its time zone.
- **Idea**: a one-paragraph pitch and the smallest version that proves it works.
- **Premises**: what must be true, the most important first.
- **Evidence**: each item with its link and date.
- **Legal flags**: the rules that touch this idea, with links.
- **Unknowns**: what no source settled, and which sources were blocked.

The **attack** skill reads one of these files as its artifact. Print the command that attacks the first one.

## Limits

Search and read without asking. Ask first before anything that reaches another person or costs money, such as posting a question, signing up for a paid data service, or contacting the event organizers.

## Report

Save the full report as `think-<topic>.md` next to the handoff files, and show the user the main parts.

- **Frame**: the mode, input, users, country, time left, and limits, with guesses marked.
- **Ideas**: the ranked table with each score, its reason, its source, and any gate that is not proven here.
- **Top three**: a short pitch for each, and the path of its handoff file.
- **Hackathon rules**: the criteria, required technology, deadline with its time zone, and what to submit, when the target is a hackathon.
- **Legal flags**: the rules that touch the top ideas, with links. This is research, not legal advice.
- **Dropped**: ideas you removed and why.
- **Unknowns**: what no source settled, and the cheapest way to settle each.
- **Sources**: the blocked ones, with what each would have changed and what the user can provide to open it. Then the rejected ones, with the reason.
- **Next**: the exact command that attacks the first idea, or the cheapest step when no idea passed.

Write the report per `../defense/references/technical-writing.md`. Put the top idea first.
