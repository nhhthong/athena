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

athena is a set of three agent skills for Claude Code, Codex, Antigravity, and Cursor. It finds product ideas, tests a plan, idea, spec, or hackathon entry from the side of the people who will use it, pay for it, or judge it, and writes the documents, all before anyone writes the code.

All three skills follow one rule. A finding counts only when a page opened in the session or a command run in the session backs it. Everything else is dropped or marked as unproven.

## Commands

| Command | What it does |
| --- | --- |
| `think` | Finds product ideas. It sends parallel subagents to scan launch boards such as Product Hunt, verified revenue on TrustMRR, Google Trends and app charts, and real complaints across the internet. It checks the law in the country where you plan to publish, and for a hackathon it reads the judging criteria, technical requirements, and submission rules. It ranks ideas by evidence and hands the best to `attack`. |
| `attack` | Treats the artifact as wrong until proven otherwise. It lists every premise the artifact depends on, then tests each one against rivals, real user need, the runtime environment, the sponsor's motive, the design, and the numbers. It checks and argues against each finding, then returns **ship**, **fix**, or **kill**, and saves a report. |
| `defense` | Writes a spec, RFC, ADR, README, runbook, API reference, or tutorial. It traces every claim to a source or a run, runs every command from a clean start, answers each `attack` finding by id, and tests the result on a reader who knows nothing else. |

## Installation

### Claude Code

```
/plugin marketplace add nhhthong/athena
/plugin install athena@athena
```

Claude Code adds the plugin name to each skill, so the commands are `/athena:think`, `/athena:attack`, and `/athena:defense`.

### Codex

Codex loads skills from `~/.agents/skills` for every project, or from `.agents/skills` inside one repository.

```bash
git clone --depth 1 https://github.com/nhhthong/athena
mkdir -p ~/.agents/skills
cp -r athena/skills/* ~/.agents/skills/
```

Run a skill with `$think`, `$attack`, or `$defense`, or pick it from `/skills`.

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

`think` saves its top three ideas as `think-<topic>.md`, which `attack` can read.

Attack a spec or an idea:

```
/athena:attack docs/spec.md
```

`attack` saves its report as `attack-spec.md` next to the spec. Each finding has an id, such as `A1`.

Write the version that survives the attack:

```
/athena:defense write the RFC for docs/spec.md and answer every finding in docs/attack-spec.md
```

In Codex, use `$think`, `$attack`, and `$defense` in place of the slash commands.

## How the commands fit together

1. `think` scans the market, collects complaints, and checks the law, then ranks ideas by evidence and saves the best three.
2. `attack` restates the artifact, picks a quick or full depth, lists its premises, and assigns a test for each one to an angle.
3. It sends one subagent per angle at the same time: premises, rivals, need, environment, motive, history, design, and numbers. When `think` already gathered evidence, the angles start from it and look for what would disprove it.
4. It opens every source again, runs every command again, and argues once against each finding from the artifact's side.
5. It grades each finding as kill, fix, or note, and gives a verdict.
6. `defense` reads the report and writes the document. A kill finding becomes a cut or a non-goal. A fix finding becomes a requirement, a design change, or an acceptance test. A note becomes a risk or an open question. The document is not done while a finding lacks an answer.

## Repository layout

```
.claude-plugin/
  plugin.json          Claude Code plugin manifest
  marketplace.json     Claude Code marketplace entry
plugin.json            Plugin manifest for Antigravity and Cursor
skills/
  think/
    SKILL.md
    scans/             Market, pain, and law scans
  attack/
    SKILL.md
    angles/            Rivals, need, environment, motive, history, design
    references/        Method notes: restating, reframing, premises, numbers, proof
  defense/
    SKILL.md
    references/        Writing rules, how-to-explain notes, cold-reader test
assets/
  athena-header.png
```

## Contributing

Issues and pull requests are welcome. Keep each skill short and written as instructions. Every new rule states what proof it needs and what it returns.

## License

athena is released under the [MIT License](LICENSE).
