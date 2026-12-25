---
name: think
description: "Use for /think, athena:think, 'find me a product idea', 'what should I build', 'ideas for this hackathon', 'what problem is worth solving', or before you have a spec to attack. Sends parallel subagents to scan launch boards and revenue data, collect real complaints from the internet, and check the law where you plan to publish, plus the rules when the target is a hackathon. Ranks ideas by evidence and hands the best ones to attack."
disable-model-invocation: true
---

# Think

Find product ideas that real evidence supports. An idea makes the list only when someone's complaint, someone's payment, or a rule you have read points to it. Hand the best ideas to the **attack** skill. Do not build anything.

Files used below:

- Scan guides: `references/scan-*.md` next to this file.
- Method references: `../attack/references/in-your-own-words.md`, `../attack/references/reframe.md`, and `../attack/references/principle-explain-the-number.md`.
- Writing rules: `../defense/references/technical-writing.md` and `../defense/references/unslop.md`.

## 1. Frame

Restate what the user is looking for per `../attack/references/in-your-own-words.md`, in two or three sentences that cover:

- **Target**: a hackathon, a side business, an internal tool, or open exploration. For a hackathon, get the event page link.
- **Who it is for**: the users or market the user has in mind, or "open".
- **Country**: where the user plans to publish or sell. If they have not said and nothing in the conversation shows it, ask. Do not guess, because the law scan depends on it.
- **Limits**: time until the deadline, team size, budget, the stack the user knows, and anything they refuse to build.

Ask one question if the target or the country is missing. Fill the rest from the conversation and mark each guess as a guess.

If the area has no standard name yet, run `../attack/references/reframe.md` first, so the scans search with the terms that practitioners use.

## 2. Fan out

Start the three scans at once, each in its own subagent. Use the Agent tool in Claude Code, or the tool's own subagent feature elsewhere. When the tool has no subagents, run the scans one after another yourself.

| Scan | Guide | Covers |
| --- | --- | --- |
| Market | `references/scan-market.md` | Launch boards, verified revenue, search and app charts. For a hackathon: the judging criteria, technical requirements, and submission rules. |
| Pain | `references/scan-pain.md` | Complaints and workarounds across forums, Reddit, reviews, issue trackers, and job posts. |
| Law | `references/scan-law.md` | The rules that apply in the target country to the kinds of product the other scans point to. For a hackathon entry that the user will not sell or publish, run only the short check in the guide. |

Each brief holds the frame from step 1, the path of its guide, and these instructions:

> Follow the guide to the end. Back every item with a link and the date you opened it, or mark it as your inference. Report nothing you did not open. Keep the user's words and numbers exact.

The law scan starts with the frame alone. When the market and pain scans finish, send it their top problem areas so it can check those first.

Each scan stops when three more searches add nothing new, and reports where it stopped.

When the tool has no subagents, run the scans yourself in this order: Market, Pain, Law. Write each result to `think-<topic>.<scan>.md` before you start the next, and keep only a three-line summary of it in your working notes.

## 3. Turn evidence into ideas

1. Group the pain points that describe the same problem. Count separate people, not posts.
2. For each group, write one idea: who has the problem, what the product does about it, and the smallest version that proves it works.
3. Attach the evidence. Check every count and revenue figure per `../attack/references/principle-explain-the-number.md`. Each idea needs at least one complaint from a real user and at least one sign that someone pays or would pay, such as a competitor's price, verified revenue in the same niche, or a job post. An idea with neither is dropped.
4. For a hackathon, map each idea to the judging criteria and the required technology. An idea that breaks a submission rule is dropped.

## 4. Rank

Score each idea from 1 to 5 on each line, and give the reason and the source for each score.

- **Pain**: how many people, how often, and how much it costs them.
- **Payment**: proof that people pay for this or something near it.
- **Gap**: how well the existing products cover it, from their reviews and complaints.
- **Fit to limits**: how well it matches the user's time, team, budget, and stack.
- **Fit to judging**: for a hackathon only, how well it scores on each judging criterion and uses the required technology. Leave this line out otherwise.
- **Legal risk**: from the law scan. A 1 means the idea needs a license or approval that the user cannot get in time. Score it 5 when no rule found applies.

Sort by the total. When two totals tie, put the idea with stronger payment evidence first. Show the scores, so that the user can weigh them differently.

## 5. Hand off

Write the top three ideas as `think-<topic>.md` in the current folder. For each idea, give a one-paragraph pitch, the premises it depends on, and its evidence. The **attack** skill reads this file as its artifact. Offer to run **attack** on the first idea.

## Limits

Search and read without asking. Ask first before anything that reaches another person or costs money, such as posting a question, signing up for a paid data service, or contacting the event organizers.

## Report

- **Frame**: the target, users, country, and limits, with guesses marked.
- **Ideas**: the ranked table with each score, its reason, and its source.
- **Top three**: a short pitch for each, and the path of the handoff file.
- **Hackathon rules**: the criteria, required technology, deadline with its time zone, and what to submit, when the target is a hackathon.
- **Legal flags**: the rules that touch the top ideas, with links. This is research, not legal advice.
- **Dropped**: ideas you removed and why.
- **Unknowns**: what no source settled, and the cheapest way to settle it.

Write the report per `../defense/references/technical-writing.md`. Put the top idea first.
