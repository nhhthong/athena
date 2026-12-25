<p align="center">
  <img src="assets/athena-header.png" alt="Athena with spear, owl, and shield" width="300">
</p>

<h1 align="center">athena</h1>

<p align="center">
  Attack a spec until only proven findings remain. Then write the documents that survive the attack.
</p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue.svg" alt="MIT license"></a>
</p>

## Overview

athena is a pair of agent skills for Claude Code, Codex, Antigravity, and Cursor. It tests a plan, idea, spec, or hackathon entry from the side of the people who will use it, pay for it, or judge it, before anyone writes the code.

Both skills follow one rule. A finding counts only when a page opened in the session or a command run in the session backs it. Everything else is dropped or marked as unproven.

## Commands

| Command | What it does |
| --- | --- |
| `attack` | Treats the artifact as wrong until proven otherwise. It lists every premise the artifact depends on, then tests each one against rivals, real user need, the runtime environment, the sponsor's motive, the design, and the numbers. It checks and argues against each finding, then returns **ship**, **fix**, or **kill**, and saves a report. |
| `defense` | Writes a spec, RFC, ADR, README, runbook, API reference, or tutorial. It traces every claim to a source or a run, runs every command from a clean start, answers each `attack` finding by id, and tests the result on a reader who knows nothing else. |

## Installation

### Claude Code

```
/plugin marketplace add nhhthong/athena
/plugin install athena@athena
```

Claude Code adds the plugin name to each skill, so the commands are `/athena:attack` and `/athena:defense`.

### Codex

Codex loads skills from `~/.agents/skills` for every project, or from `.agents/skills` inside one repository.

```bash
git clone --depth 1 https://github.com/nhhthong/athena
mkdir -p ~/.agents/skills
cp -r athena/skills/* ~/.agents/skills/
```

Run a skill with `$attack` or `$defense`, or pick it from `/skills`.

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

Attack a spec:

```
/athena:attack docs/spec.md
```

`attack` saves its report as `attack-spec.md` next to the spec. Each finding has an id, such as `A1`.

Write the version that survives the attack:

```
/athena:defense write the RFC for docs/spec.md and answer every finding in docs/attack-spec.md
```

In Codex, use `$attack` and `$defense` in place of the slash commands.

## How the two commands fit together

1. `attack` restates the artifact, lists its premises, and writes a test for each one.
2. It sends one subagent per angle at the same time: premises, rivals, need, environment, motive, history, design, and numbers.
3. It opens every source again, runs every command again, and argues once against each finding from the artifact's side.
4. It grades each finding as kill, fix, or note, and gives a verdict.
5. `defense` reads the report and writes the document. A kill finding becomes a cut or a non-goal. A fix finding becomes a requirement, a design change, or an acceptance test. A note becomes a risk or an open question. The document is not done while a finding lacks an answer.

## Repository layout

```
.claude-plugin/
  plugin.json          Claude Code plugin manifest
  marketplace.json     Claude Code marketplace entry
plugin.json            Plugin manifest for Antigravity and Cursor
skills/
  attack/
    SKILL.md
    angles/            Guides for each angle of attack
  defense/
    SKILL.md
    references/
      writing.md       Writing rules for reports and documents
assets/
  athena-header.png
```

## Contributing

Issues and pull requests are welcome. Keep each skill short and written as instructions. Every new rule states what proof it needs and what it returns.

## License

athena is released under the [MIT License](LICENSE).
