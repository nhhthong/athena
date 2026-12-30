<p align="center">
  <img src="assets/athena-header.png" alt="Athena with spear, owl, and shield" width="300">
</p>

<h1 align="center">athena</h1>

<p align="center">
  Find an idea that evidence supports. Attack it until only proven findings remain. Then write the documents that survive the attack.
</p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue.svg" alt="MIT license"></a>
</p>

## Overview

athena is a set of five agent skills for Claude Code, Codex, Antigravity, and Cursor. It finds product ideas, tests a plan, idea, spec, or hackathon entry from the side of the people who will use it, pay for it, or judge it, and writes the documents, all before anyone writes the code. Two more skills solve hard problems: `optimize` improves a number, and `crack` finds a way into a problem that has none.

All five skills follow one rule. A finding counts only when a page opened in the session or a command run in the session backs it. Everything else is dropped or marked as unproven.

Each page also passes a source filter. Copied articles, affiliate lists, and figures without a source are rejected, and a page counts only for the kind of claim it can prove. When a site blocks access, the skill tells you before it starts, and says whether an API key, an export, or a pasted page would open it. Keys stay in environment variables, never in the chat.

`think` uses at most 60 web searches. `attack` uses at most 40 at quick depth and 120 at full depth. Claude Code allows 200 in one session, so start a new session before you attack a second idea.

## Which command to start with

`think`, `attack`, and `defense` first settle two things: what you are making, and what you already have.

| You have | Hackathon | SaaS, mobile app, or plugin |
| --- | --- | --- |
| Nothing yet | `think`: reads the event rules first, then ranks ideas by judging fit and build time | `think`: needs a real complaint and a sign of payment for each idea, and checks the law |
| A brief you must follow, such as event rules or a client request | `think`, with the brief as constraints | `think`, with the brief as constraints |
| An idea or a spec | `attack`: checks the entry against the rules and the judging criteria | `attack`: checks the law, store policy, channel, retention, and unit cost |

Internal tools and client work are supported too. Internal tools skip the payment and viability checks.

For a problem to solve:

| Your problem | Command |
| --- | --- |
| It works, but a number has to improve: speed, cost, memory, a score, or a schedule | `optimize` |
| Nobody knows how to solve it, or every try has failed | `crack` |
| It worked before and now it is broken | Neither. Use a debugging tool. |

## Commands

| Command | What it does |
| --- | --- |
| `think` | Finds product ideas. It sends parallel subagents to scan launch boards such as Product Hunt, verified revenue on TrustMRR, Google Trends and app charts, and real complaints across the internet. For a product it checks the law in the country where you plan to publish, and for a hackathon it reads the judging criteria, technical requirements, and submission rules. It ranks ideas by evidence and hands the best to `attack`. |
| `attack` | Treats the artifact as wrong until proven otherwise. It lists every premise the artifact depends on, then tests each one against the law or the event rules, viability, rivals, real user need, the runtime environment, the sponsor's motive, the design, and the numbers. It checks and argues against each finding, then returns **ship**, **fix**, **unproven**, or **kill**, and saves a report. It returns **ship** only when evidence supports every top premise. |
| `defense` | By default writes the full document set of a professional software project into `docs/`: PRD (or GDD for a game), SRS, architecture, ADRs, design, data model, API, interface, threat model, test plan and cases, deployment, runbook, user guide, project plan, traceability matrix, and changelog. Missing facts stay visible as `TBD`. A design choice that nobody has made yet is filled in and marked **Proposed**. A hackathon entry and a free developer library get a short set. Name a document to get only that one, including an RFC, ADR, README, runbook, API reference, tutorial, or hackathon submission. It traces every claim to a source or a run, runs every safe command from a clean start and marks the rest as not run, answers each `attack` finding by id, and tests the result on a reader who knows nothing else. |
| `optimize` | Improves one number under constraints. It measures a baseline, works out the best result that is possible, changes one thing at a time, and keeps a change only when the gain is larger than the noise. |
| `crack` | Works on a problem with no known way in. It builds a checker and small cases, looks for a known twin, tries two or three different routes, and attacks its own answer. It returns a checked solution, a proof that the problem cannot be solved, or the exact point that is still open. |

## Installation

### Claude Code

```
/plugin marketplace add nhhthong/athena
/plugin install athena@athena
```

Claude Code adds the plugin name to each skill, so the commands are `/athena:think`, `/athena:attack`, `/athena:defense`, `/athena:optimize`, and `/athena:crack`. The skills start only when you type the command.

### Codex

Codex loads skills from `~/.agents/skills` for every project, or from `.agents/skills` inside one repository.

```bash
git clone --depth 1 https://github.com/nhhthong/athena
mkdir -p ~/.agents/skills
cp -r athena/skills/* ~/.agents/skills/
```

Run a skill with its name, such as `$think` or `$crack`, or pick it from `/skills`. Codex turns off network access for commands by default, and its web search may read a cached index. Turn on network access and live search before you run `think` or `attack`.

### Antigravity

Install the plugin with the Antigravity CLI:

```bash
agy plugin install https://github.com/nhhthong/athena
```

The Antigravity IDE documentation lists no folder for plugin skills. For the IDE, copy the skills into the global skills folder:

```bash
git clone --depth 1 https://github.com/nhhthong/athena
mkdir -p ~/.gemini/config/skills
cp -r athena/skills/* ~/.gemini/config/skills/
```

Antigravity may start a skill on its own when a request matches its description. Each skill then asks before it starts a large job.

In the CLI, run `/skills reload` after you change skills while it is running.

### Cursor

Cursor loads skills from `~/.cursor/skills` and `~/.agents/skills`.

```bash
git clone --depth 1 https://github.com/nhhthong/athena
mkdir -p ~/.cursor/skills
cp -r athena/skills/* ~/.cursor/skills/
```

## Usage

Find ideas for a hackathon or a market:

```
/athena:think ideas for a developer tools hackathon, publishing in Germany
```

`think` saves its full report as `think-<topic>.md` and its top three ideas as `think-<topic>-1.md` to `think-<topic>-3.md`. Give one of them to `attack`.

Attack a spec or an idea:

```
/athena:attack docs/spec.md
```

`attack` saves its report as `attack-spec.md` next to the spec. Each finding has an id, such as `A1`.

Write the version that survives the attack:

```
/athena:defense write the RFC for docs/spec.md and answer every finding in docs/attack-spec.md
```

Solve a hard problem:

```
/athena:optimize make scripts/report.py finish in under 10 seconds with the same output
/athena:crack pick the most valuable bookings when at most 3 can overlap; two greedy tries gave wrong answers
```

In Codex, use `$` and the skill name in place of the slash commands.

## How the commands fit together

1. `think` settles the mode, the input, the country, and the time left. It scans the market and collects complaints, then checks the law. It drops ideas that fail the gates of their mode, ranks the rest, and saves the best three, one file each.
2. `attack` restates the artifact, picks a quick or full depth, lists its premises, and assigns a test for each one to an angle.
3. It sends one subagent per angle: premises, rules, viability, rivals, need, environment, motive, history, and numbers. The design angle runs last and uses their findings. When `think` already gathered evidence, the angles start from it and look for what would disprove it.
4. It grades each finding as kill, fix, or note. It checks each kill and fix finding a second time and argues against it once from the artifact's side.
5. It gives a verdict. An untested top premise makes the verdict unproven, never ship.
6. `defense` reads the report and writes the document. It stops on a kill verdict unless you tell it to go on. A fix finding becomes a requirement, a design change, or an acceptance test. A note becomes a risk or an open question. The document is not done while a finding lacks an answer.

## Repository layout

```
.claude-plugin/
  plugin.json          Claude Code plugin manifest
  marketplace.json     Claude Code marketplace entry
plugin.json            Plugin manifest for Antigravity and Cursor
skills/
  think/
    SKILL.md
    agents/            Codex setting, the same in every skill
    references/        Market, pain, and law scan guides
  attack/
    SKILL.md
    references/        Frame, modes, evidence and access rules shared by the skills, and angle guides
  defense/
    SKILL.md
    references/        Document sets, required sections, and writing rules
  optimize/
    SKILL.md
    references/        Benchmark checklist
  crack/
    SKILL.md
assets/
  athena-header.png
```

## Contributing

Issues and pull requests are welcome. Keep each skill short and written as instructions. Every new rule states what proof it needs and what it returns.

## License

athena is released under the [MIT License](LICENSE).
