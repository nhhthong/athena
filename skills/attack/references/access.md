# Access check

The main agent does this once, before it starts any subagent.

1. Open one page that you know is up. If that fails, the tool has no network and no site is to blame. Codex turns command network access off by default, and its search may read a cached index. Ask the user to turn both on. Otherwise label the results as cached.
2. Send one small request to each source the job needs most. If it fails, try your other ordinary way, such as the page-fetch tool or a shell request. Sites often refuse one and answer the other.
3. If both fail, read `access-routes.md` and try the public route there, then another source of the same kind.
4. If a source that matters is still blocked, tell the user in one message what it would have shown, how the result suffers, and what they can do: give API access, paste or export the page, or go on without it. Wait for the answer. If nobody can answer, go on without it and say so.

Do not get around a login, a CAPTCHA, or a block. Do not use an unofficial scraper.

Tell each subagent which sources work, by which route, and which are blocked.

## Search budget

Claude Code allows 200 web searches in a session, and subagents share that number. The skill sets the total. Divide it between the subagents, and give more to those that test what matters most. Tell the user the total before you start. When a search returns a limit notice, what it was meant to settle is untested.
