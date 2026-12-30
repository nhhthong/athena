# Access routes

Read this only when a source is blocked. Checked on 2026-12-30. Terms change, so open the official page before you ask the user for a key, and tell them of any clause on commercial use or on giving the data to an AI model. If a clause bars this use, do not ask.

| Source | Without a key | With the user's help |
| --- | --- | --- |
| Hacker News | `https://hn.algolia.com/api/v1/search?query=...` | |
| Stack Exchange | `https://api.stackexchange.com/2.3/search/advanced?q=...&site=stackoverflow`, 300 requests a day | A key raises the quota |
| Apple charts | `https://itunes.apple.com/us/rss/topgrossingapplications/limit=5/genre=6007/json`, with the country and genre changed | |
| Apple reviews | `https://itunes.apple.com/us/rss/customerreviews/id=<app id>/sortBy=mostRecent/json` | |
| Google Play | The app's page shows a few reviews, often old | Pasted reviews |
| GitHub | Public API | A read-only token for public repositories. An ordinary `gh` login can write, so use it only to read. |
| Product Hunt | Public leaderboard. The official MCP server needs no key, but the user has to connect it. | The API bars commercial use without permission: https://api.producthunt.com/v2/docs |
| TrustMRR | Public profiles | The API bars giving its data to an AI model without written permission: https://trustmrr.com/terms |
| Google Trends | Often error 429 | A CSV export. The API is an alpha that needs an application. |
| Reddit | Often refused | Pasted threads. Reddit has to approve API access, so ask for a key only if the user has one. |
| G2, Capterra, Trustpilot, Devpost | Often error 403 | Pasted pages. G2 gives tokens to some accounts. |

## Keys

Never ask for a key in the chat. Name an environment variable, and ask the user to set it in their own terminal and restart the session there. Check it with `[ -n "$NAME" ] && echo set`. Send it only to that service's official host. Never write it to a file, a brief, or a report. If a key shows up in the chat or in output, stop using it and tell the user to revoke it.
