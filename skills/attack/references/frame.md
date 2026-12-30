# Frame

Settle five fields before any other work. Take them from the conversation and the files the user gave, and mark each guess as a guess. If a field that the mode needs is still missing, ask one question that covers everything missing.

- **Mode**
  - **Hackathon**: an entry that judges score. Read `mode-hackathon.md`. Get the event page link or the rules document.
  - **Product**: a SaaS, a mobile app, a game, a plugin, or anything else that people will buy or install. Read `mode-product.md`. Open exploration counts as this mode.
  - **Client work**: a product built to a client's request. Use the product mode without its Viability angle. The client's request is the brief, and it counts as proof of need for the client.
  - **Internal**: a tool for the user's own team. Neither mode file applies. The need comes from the team's own account, tickets, or logs, so ask for them now. A dated account from a named role in the team counts as proof of need. Nobody has to pay for it, so leave out payment and viability.
- **Input**
  - **Nothing**: the user has an area or a question.
  - **Brief**: a document that sets constraints the user cannot change, such as event rules, a sponsor's challenge, or a client's request.
  - **Proposal**: a document that makes choices the user can change, such as an idea, a plan, a spec, or a `think-<topic>-<n>.md` file.
- **Country**: where the user will publish or sell. A product always needs it. A hackathon entry needs it only if the user will also publish or sell it. An internal tool needs it when it handles personal data. Do not guess it, because the legal check depends on it.
- **Time left**: until the deadline or the planned launch. A hackathon always needs it, with the time zone.
- **Limits**: team size and skills, budget, the stack the user knows, and anything they refuse to build. **think** always needs these.

If a hackathon entry will become a product later, use the hackathon mode and add the full legal check and its license gate.

If the idea exists only in the chat, save it word for word to `idea-<topic>.md` first. That file is the artifact.

## Route by input

| Input | Skill | How to use the input |
| --- | --- | --- |
| Nothing | **think** | Run every scan |
| Brief | **think** | Read it first. Each requirement in it is a constraint on every idea. Do not attack it. |
| Proposal | **attack** | It is the artifact |
| Brief and proposal | **attack** | The proposal is the artifact. The brief is what the Rules angle checks it against. |

If the user started the other skill, say which one fits and why, print its command, and stop. Go on only if the user says to.

## Hand over

Copy the five fields to the top of every file you save, so the next skill does not ask again. End your reply with the exact next command and its file path. In Claude Code that is `/athena:think`, `/athena:attack`, or `/athena:defense`. In Codex it is `$think`, `$attack`, or `$defense`.
