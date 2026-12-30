# Frame

Settle these before any other work, from the conversation and the user's files. Mark each guess. Ask one question that covers everything still missing.

- **Mode**
  - **Hackathon**: judges score it. Read `mode-hackathon.md`, and get the event page or the rules.
  - **Product**: people will buy or install it, such as a SaaS, an app, a game, or a plugin. Read `mode-product.md`. Open exploration counts as this mode.
  - **Client work**: product mode without Viability. The client's request is the brief and proves the client's need.
  - **Internal**: a tool for the user's own team. No mode file. Ask for the team's account, tickets, or logs, which prove the need. Leave out payment and viability.
- **Input**
  - **Nothing**: an area or a question.
  - **Brief**: constraints the user cannot change, such as event rules or a client's request.
  - **Proposal**: choices the user can change, such as an idea, a plan, or a spec. If it exists only in the chat, save it word for word as `idea-<topic>.md`.
- **Country**: where it will be published or sold, or where an internal tool handles personal data. Never guess it.
- **Time left**, with the time zone for a hackathon.
- **Limits**: team, budget, known stack, and what the user refuses to build.

A hackathon entry that will also be sold stays in hackathon mode and adds the full legal check.

## Route

| Input | Skill |
| --- | --- |
| Nothing, or only a brief | **think**. Each requirement in the brief is a constraint on every idea. |
| A proposal, with or without a brief | **attack**. The brief is what the Rules angle checks it against. |

If the user started the other skill, name the right one, print its command, and stop unless they say to go on.

## Hand over

Put the frame at the top of every file you save. End your reply with the exact next command and its path: `/athena:<skill>` in Claude Code, `$<skill>` in Codex.
