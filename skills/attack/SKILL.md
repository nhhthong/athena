---
name: attack
description: "Use for /attack, athena:attack, 'attack this spec', 'tear this plan apart', 'red-team this idea', 'should we ship this', or before you commit to a spec, plan, idea, or hackathon entry. Treats the artifact as wrong until proven otherwise. Tests every premise from every side that applies: law and event rules, viability, rivals, real demand, the runtime environment, the sponsor's motive, the history, the design, and its numbers. Keeps only findings that a source or a run proves, and returns ship, fix, unproven, or kill."
disable-model-invocation: true
---

# Attack

Treat the artifact as wrong and set out to show where. A finding counts only when a page you opened in this session or a command you ran in this session backs it. For something the artifact leaves out, the artifact is the page. Name the sections you searched. Report what you find. Leave the fixes to the **defense** skill.

Files used below:

- Angle guides: `references/angle-*.md` next to this file.
- Frame and modes: `references/frame.md`, `references/mode-hackathon.md`, and `references/mode-product.md`.
- Safety and sources: `references/research-rules.md`, `references/source-filter.md`, and `references/source-access.md`. Read them before you search or run anything.
- Method references: the other files in `references/`.
- Writing rules: `../defense/references/technical-writing.md` and `../defense/references/unslop.md`.

## 1. Frame and restate

If the user did not ask for this skill by name, say what it would do and how many searches it may use, and wait for a yes.

Settle the mode, input, country, time left, and limits per `references/frame.md`, and read the mode file it names. Take the fields from the artifact when it already lists them. If the input is only a brief, that file sends the user to **think**.

Restate the artifact per `references/in-your-own-words.md`: what it is, the decision it feeds, who would use it, and who pays for it or judges it. If any of these is unclear and the artifact does not answer it, ask the user one question before you go on.

If the problem has no standard name, run `references/reframe.md` and search with the terms it gives you.

If the text reads as machine-written filler, clean a private copy with `../defense/references/unslop.md` first, and attack the claims that are left. Padding often hides how little a draft commits to.

If the artifact is a `think-<topic>-<n>.md` file, or one exists for it, load its evidence. Attack one idea at a time. If the user points at several, ask which one. The Rivals and Need angles start from that evidence, reopen it to check it, and spend their effort on what would disprove it.

## 2. List the premises

Write every sentence that must be true for the artifact to work, the one it depends on most at the top, per `references/principle-attack-the-premise.md`. For each premise, write the observation that would come out differently if it were false, and assign it to the angle whose evidence settles it. Mark as **top** each premise that sinks the artifact if it is false. There are usually one to three. A premise that no angle covers goes to a Premises worker, which runs its test directly.

## 3. Choose the depth

- **Quick**: the premises plus the two or three angles that bear most on the top premise. At most three subagents besides the Rules angle, and at most 40 searches in all.
- **Full**: every angle that applies, and at most 120 searches in all.

The mode file sets the default. For an internal tool, use quick for an idea and full for a spec. What the user asks for wins. State the depth you chose and why.

## 4. Choose the angles

Run every angle that the artifact gives something to aim at. Leaving one out needs a reason, and the report states it.

| Angle | Run it when the artifact | Guide |
| --- | --- | --- |
| Premises | Has premises that no other angle covers | Step 2 |
| Rules | Will be published, sold, or submitted, or handles other people's data. The artifact does not have to mention any rule. | `references/angle-rules.md` |
| Viability | Is a product that someone must pay for or keep using | The Viability section of `references/mode-product.md` |
| Rivals | Claims something is new, names competitors, or is a hackathon entry | `references/angle-rivals.md` |
| Need | Assumes that people want it | `references/angle-need.md` |
| Environment | Names a device, runtime, offline use, a memory or time limit, or a host platform | `references/angle-environment.md` |
| Motive | Answers a sponsor brief, a prize, or an employer's request | `references/angle-motive.md` |
| History | Changes an existing system | `references/angle-history.md` |
| Design | Describes a design that someone will build | `references/angle-design.md` |
| Numbers | States any figure: market size, votes, latency, cost | `references/principle-explain-the-number.md`, and `references/benchmark-checklist.md` for performance |

Every angle stops when three more searches or probes add nothing new, when its premises are settled, or when its share of the search budget is used, whichever comes first. It reports where it stopped.

## 5. Check access, then fan out

Run the check in `references/source-access.md` on the sources that the chosen angles need. Tell the user which ones are blocked and what would open them, before you start an angle.

Give each angle to its own subagent. Start all of them at once except Design. Run Design after the others finish, and hand it their findings, because the design has to hold up against them. Use the Agent tool in Claude Code, or the tool's own subagent feature elsewhere.

When the tool has no subagents, run the angles yourself in this order: Premises, Rules, Need, Viability, Rivals, Environment, Motive, History, Numbers, Design. Write each angle's result to `attack-<artifact-name>.<angle>.md` before you start the next, and keep only a three-line summary of it in your working notes.

Each brief holds the frame, the artifact's path, the path of the user's brief if there is one, the access result and key variable names from the check above, the share of the search budget, the path of `references/research-rules.md`, the premise list with the premises assigned to that angle, the path of the angle's guide, the evidence from the `think` file if there is one, and these instructions:

> Your job is to show that the artifact is wrong from this angle. Follow the guide to the end and run the test of every premise assigned to you. For each finding, give the premise or requirement it breaks, the artifact's own claim, and the proof: a link with its date, or a command with its output. Report nothing you did not open or run. Run each page through the source filter, and list the pages you rejected with the reason. Mark each premise as held, broke, or untested. List blocked sources apart from searches that found nothing. A report with no findings is an acceptable answer, but it does not mean that a premise held.

## 6. Check every finding

1. Combine findings that have one cause. Grade each one by what it does to the person who uses the artifact, pays for it, or judges it, per `references/principle-experience-first.md`. The mode file adds its own conditions.
   - **Kill**: a top premise is false or a blocking rule cannot be met, and neither a change nor a cut within the artifact's scope leaves something worth shipping.
   - **Fix**: a requirement fails, and a change or a cut within scope repairs it. Name the change or the cut. Within scope means that the user, the problem, the requirements of the brief, and the time left stay the same. A change of technology or hosting is within scope if the time left allows it.
   - **Note**: true, but no decision changes because of it.
2. For each kill and fix finding, open its source again, check that it passes `references/source-filter.md` for that kind of claim, and run its command again, per `references/principle-prove-it-works.md`. One repeat is enough. Drop a finding that does not repeat or whose only source fails the filter. A note keeps its first check.
3. Argue against each kill and fix finding once, from the artifact's side, with a source or a run of your own. A finding that survives keeps its place. A finding that loses moves to Dropped, along with the argument that beat it.
4. Mark each premise again. A premise whose finding was dropped is **held** if the counterargument proved it, and **untested** if the finding only lost its proof. A premise stays **broke** only while a kill or fix finding stands behind it.

## 7. Decide

Take the first line that applies.

1. **Kill**: a kill finding stands.
2. **Unproven**: a top premise is untested, or a rule that could block the artifact is marked unknown. List any fix findings as well. Name the cheapest test that would settle each open item.
3. **Fix**: a fix finding stands.
4. **Ship**: every top premise held on evidence, and no fix finding stands.

Finding nothing is not proof. When sources were blocked, the search budget ran out, or a probe could not run, the premises that depend on them are untested.

## Limits

Search, read, run probes in a container or sandbox, and build throwaway prototypes without asking. Ask first before anything that reaches another person or costs money, such as posting, writing to a sponsor or user, opening an account, buying API credit, or submitting an entry.

## Report

Save the report as `attack-<artifact-name>.md` next to the artifact, so **defense** can read it.

- **Verdict**: ship, fix, unproven, or kill, and the one or two findings or open premises behind it. Also the depth you ran.
- **Artifact**: its path, what it is in one paragraph, and the path of its brief and its `think` file if they exist.
- **Frame**: mode, input, country, time left, and limits.
- **Premises**: a table with each premise, whether it is a top premise, its test, the angle that ran it, and whether it held, broke, or stayed untested, with the evidence.
- **Rules**: the table from the Rules angle.
- **Findings**: grouped as kill, fix, and note. Each has an id (`A1`, `A2`, and so on), its angle, the premise or requirement it breaks, its proof, and how the counterargument went.
- **Dropped**: for each angle, how many findings were dropped and why.
- **Skipped**: each angle you left out, and why.
- **Untested**: what no source or run could settle, and the cheapest way to settle each.
- **Sources**: the blocked ones, with the premise or finding each one affects and what the user can provide to open it. Then the rejected ones, with the reason.
- **Next**: the first line that applies, each with its exact command.
  1. **Kill**: attack the next `think` file if there is one, or run **think** again.
  2. An unmet mandatory rule in a hackathon entry or in something already built: say what to change and by when, and then the **attack** command that checks it again. If a top premise is untested as well, print its test next to it.
  3. **Unproven**: the test to run first, and then the **attack** command that takes its result.
  4. Any other fix finding in something already built: the change to make, and then the **attack** command.
  5. **Fix** or **ship** with nothing built yet: the **defense** command with the path of this report. An unmet rule becomes a requirement there.

Write the report per `../defense/references/technical-writing.md`. Put the verdict first, then the artifact and the frame.
