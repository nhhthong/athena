# Source access

Some sites refuse automated access, limit it, or need a login or a key. A blocked source says nothing about whether evidence exists. The user has to know about each one, because a key or a paste from them may change the result.

## Check before you start

Do this yourself, before you start any subagent.

1. Check the host. Make one request to a page you know is up. If it fails, the tool has no network, and no site is to blame. In Codex, command network access is off by default and web search may read a cached index. Ask the user to turn on network access and live search. If they do not, label each result as cached, and do not write that you opened the page today.
2. List the sources that the job needs most. Make one small request to each.
3. If a request fails, try the other ordinary ways you have: the page-fetch tool, and a plain shell request. A site often refuses one and answers the other. Record which one worked.
4. If all of them fail, try the public route from the table, then a source of the same kind that passes `source-filter.md`.
5. If a source that matters is still blocked, tell the user in one message. For each source, give the error, what it would have shown, how the result suffers without it, and the options below. Then wait for the answer.
6. Put the result in every subagent's brief: which sources work, by which route, which are blocked, and the name of any key variable.

Skip step 5 when nothing important is blocked. Ask once, not once per source.

## Stay inside the search budget

Claude Code allows 200 web searches in one interactive session, and subagents count against the same limit. Other tools have their own limits.

- Before you start the subagents, multiply the number of subagents by the searches each may use. Tell the user the total in one line.
- **think** uses at most 60 searches in all. **attack** uses at most 40 at quick depth and 120 at full depth. Divide the total between the subagents, and give each brief its share. Give more to the angles that test a top premise.
- Opening a known page is not a search. Prefer it when you already have the link.
- When a search returns a limit notice, stop. Whatever it was meant to settle is untested, not absent.

## What the user can do

- **Give API access**, when the table shows an official route and its terms allow this use.
- **Open the page** in their own browser, and paste or export what it shows.
- **Go on without it.** The report then lists the source as blocked.

Do not get around a login, a CAPTCHA, or a block. Do not use an unofficial scraper, and do not pay for access, unless the user asks for that exact service.

## Routes

Checked on 2026-12-30. Access terms change. Before you ask for a key, open the official page and its terms. Tell the user of any clause on commercial use or on giving the data to an AI model. If a clause bars this use, do not ask for the key.

| Source | Without a key | With access from the user |
| --- | --- | --- |
| Hacker News | `https://hn.algolia.com/api/v1/search?query=...` | Not needed |
| Stack Overflow, Stack Exchange | `https://api.stackexchange.com/2.3/search/advanced?q=...&site=stackoverflow`, with a quota of 300 requests a day | A key raises the quota: https://api.stackexchange.com/docs/throttle |
| Apple charts | Overall: `https://rss.marketingtools.apple.com/api/v2/us/apps/top-free/10/apps.json`. One category: `https://itunes.apple.com/us/rss/topgrossingapplications/limit=5/genre=6007/json`. Change the country code and the genre number. | Not needed |
| Apple reviews | `https://itunes.apple.com/us/rss/customerreviews/id=<app id>/sortBy=mostRecent/json` | Not needed |
| Google Play | The app's public page, which shows only a few reviews and often old ones | No public API for other people's apps found. Ask for pasted reviews. |
| Trustpilot | Sometimes refuses | Ask for pasted pages. |
| GitHub | The public API, with a low limit | A fine-grained token with read-only access to public repositories. An ordinary `gh` login can also write, so use it only for read commands. |
| Product Hunt | The public leaderboard pages. The official MCP server needs no key, but the user has to connect it. | The API terms bar commercial use without permission, so do not ask for a token for product research: https://api.producthunt.com/v2/docs |
| TrustMRR | The public profile pages | The API terms bar giving its data to an AI model without written permission, so ask for a key only if the user has that permission: https://trustmrr.com/terms |
| Google Trends | Often refuses with error 429 | The official API is an alpha that needs an application: https://developers.google.com/search/apis/trends. Otherwise, a CSV export from the site. |
| Reddit | Often refused | Reddit has to approve API access first, and new requests may be closed. Ask for a key only if the user already has one. Otherwise, ask for pasted threads. |
| G2 | Often refuses with error 403 | A token from the G2 developer portal, if the user has an account that allows it: https://documentation.g2.com/docs/developer-portal |
| Capterra, Devpost | Often refuse with error 403 | No official public API found. Ask for pasted pages. |

For a source that is not in the table, look for an official API on the site's own pages.

## Handle a key safely

- Never ask the user to paste a key into the chat. Name an environment variable, such as `STACK_EXCHANGE_KEY`, and ask them to set it in their own terminal and start the session again from there.
- Ask for a read-only key with the smallest scope.
- Check that the variable is set without printing it: `[ -n "$STACK_EXCHANGE_KEY" ] && echo set`.
- Send the key only to the official host of that service, in the header that its documentation names. Never put it in a file, a report, a search query, or a subagent's brief. Give the subagent the variable's name.
- If a key shows up in the chat or in any output, stop using it and tell the user to revoke it.
- Ask before a request that costs money or uses a paid quota.

## Return

Two separate lists.

- **Searched, found nothing**: the source and the queries.
- **Blocked**: the source, the error, what it would have shown, which score, premise, or finding depends on it, and what the user can provide to open it.

Never report a blocked source as missing evidence. If one that shows up later could change a gate, a top premise, or the verdict, ask the user before you decide.
