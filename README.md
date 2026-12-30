<p align="center">
  <img src="assets/athena-header.png" alt="Athena with spear, owl, and shield" width="300">
</p>

<h1 align="center">athena</h1>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue.svg" alt="MIT license"></a>
</p>

Five skills for Claude Code, Codex, Antigravity, and Cursor. They back every claim with a page they opened or a command they ran, and mark the rest as unproven.

| Skill | Use it when | You get |
| --- | --- | --- |
| `think` | You need an idea for a hackathon, SaaS, app, or game | The top three ideas, ranked by evidence |
| `attack` | You have an idea or a spec | A verdict: ship, fix, unproven, or kill |
| `defense` | You need the documents | The full set in `docs/`, or only the one you name |
| `optimize` | It works, but a number has to improve | A measured gain, and how far it is from the limit |
| `crack` | Nobody knows how to solve it | A checked solution, a proof that there is none, or what is still open |

## Install

Claude Code:

```
/plugin marketplace add nhhthong/athena
/plugin install athena@athena
```

Antigravity CLI:

```bash
agy plugin install https://github.com/nhhthong/athena
```

Codex and Cursor (for the Antigravity IDE, copy to `~/.gemini/config/skills` instead):

```bash
git clone --depth 1 https://github.com/nhhthong/athena
mkdir -p ~/.agents/skills
cp -r athena/skills/* ~/.agents/skills/
```

## Use

```
/athena:think ideas for a developer tools hackathon, publishing in Germany
/athena:attack think-dev-tools-1.md
/athena:defense write the documents for think-dev-tools-1.md
/athena:optimize make report.py finish in under 10 seconds with the same output
/athena:crack pick the most valuable bookings when at most 3 can overlap
```

In Codex, type `$think` instead of `/athena:think`, and turn on network access and live search first.

`think` uses up to 60 web searches and `attack` up to 120. Claude Code allows 200 per session, so start a new session for each idea. If a site blocks access, the skill tells you what would open it. Keep API keys in environment variables, not in the chat.

## License

[MIT](LICENSE)
