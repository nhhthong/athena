# Technical writing

The reader is an engineer at the end of a long day who will read each sentence once. Every report from **think** and **attack** and every document from **defense** is written for that reader. A document from **defense** also goes through `unslop.md`.

## Core rules

- If a word can go without changing the meaning, it goes.
- Pick the word a colleague would say across the desk. "Start", not "initiate". "Help", not "facilitate".
- A rule exists to make the text clearer. If following it makes a sentence clumsy, rewrite the sentence some other way.
- Name things exactly: `config.yaml`, `--dry-run`, `parseInvoice()`. A description of a file is not its name.
- Do not coin vocabulary. The first time a pattern's name appears, say in plain words what it means.

## Rhythm

- Let sentence length follow the content. A sentence with two ideas becomes two sentences. A sentence with one long idea may stay long.
- An explanation may argue for a view. Reference material does not.
- Prefer the concrete case: "the import fails when a row has more than 255 columns", not "large inputs can cause problems".

## The four kinds of document

Each document serves one need. When a draft serves two, split it into two documents that link to each other. The split follows the Diátaxis framework (https://diataxis.fr).

| Kind | The reader wants to | Write it so that |
| --- | --- | --- |
| Tutorial | learn by doing | each step ends with something they can see, and you tell them what they should see. Keep theory to a clause and a link. |
| How-to guide | reach a goal they already have | it lists actions only, trusts their basic knowledge, and covers the branches they may hit. The title names the task. |
| Reference | look up a fact | it is complete, exact, and neutral, and it is ordered the same way as the thing it describes. |
| Explanation | understand why | it covers one topic: the background, the decisions, the history, the limits, and the options that lost. This is the only kind with opinions. |

## Talking to the reader

- Use "you" and the present tense.
- Name who acts. "The server rejects the request", not "the request is rejected". Keep the passive for when nobody knows or cares who acts.
- Give instructions as commands, with the condition first: "If the build fails, delete `dist/` and run it again."
- Lead with the case most readers have.
- Leave out "please", hype, and figures of speech. Never call a step "simple", "easy", or "quick".
- Start with the content, not with a sentence about what the content will be. Vary how consecutive sentences open.
- Make link text describe the destination: "the deployment guide", not "here".
- A heading states its section's point, in sentence case. Use one top heading per page and do not skip levels.
- Number steps that happen in order. Use bullets for the rest. A full sentence introduces every list, and every item in a list has the same grammatical shape.
- Code goes in code font, interface labels in bold. Use the serial comma, and finish lists instead of writing "etc."

## Sentence by sentence

- Give one instruction per sentence, and carry one idea per sentence elsewhere.
- About 20 words is the limit for an instruction and about 25 for anything else. Past that, split.
- A warning goes before the step it protects, never after.
- Keep "a" and "the", even where a telegram would drop them.
- Each term has one meaning, and each action has one verb.
- A procedure is a list of commands. It is never a story, and it is never in the passive.
- Where a word ending in "-ing" can be replaced, replace it.

## Leaving no room for misreading

- Place "only", "not", and "just" right beside the word they change.
- Untangle chains of nouns. "The cache key for user sessions", not "user session cache key".
- Each "it", "they", or "this" refers to one obvious noun. "This" never refers to a whole previous clause.
- Keep the verbs and the little words, such as "that", that show how a sentence is built.
- In a list, repeat "the" or "a" when that keeps the items apart, and make clear which items "and" and "or" connect.
- End sentences with periods. Avoid semicolons, long dashes, slashes, and "(s)". Anything in parentheses is a complete phrase.
- One name per thing, across the whole document.
- No idioms, slang, Latin abbreviations such as "e.g." and "i.e.", or metaphors.

## Pull requests, commits, and reports

- Pull request descriptions and commit messages follow all of these rules except the four kinds. A reviewer should get the point of a pull request description within a minute. Link to logs and long tables.
- Text inside a product's interface follows that product's own style guide.
- Every path is real. Every count or file tree shown is correct at the commit that adds it, and the command that produced it is given.
- When the difference matters, label each claim as a fact, an inference, or unknown. Date every source. Put every command next to the output it really printed.
