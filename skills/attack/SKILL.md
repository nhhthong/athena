---
name: attack
description: "Use for /attack, athena:attack, 'attack this spec', 'tear this plan apart', 'red-team this idea', 'should we ship this', or before you commit to a spec, plan, idea, or hackathon entry. Treats the artifact as wrong until proven otherwise. Tests every premise from every side that applies: rivals, real demand, the runtime environment, the sponsor's motive, the history, the design, and its numbers. Keeps only findings that a source or a run proves, and returns ship, fix, or kill."
disable-model-invocation: true
---

# Attack

Treat the artifact as wrong and set out to show where. A finding counts only when a page you opened in this session or a command you ran in this session backs it. Report what you find. Leave the fixes to the **defense** skill.

Files used below:

- Angle guides: `references/angle-*.md` next to this file.
- Method references: the other files in `references/`.
- Writing rules: `../defense/references/technical-writing.md` and `../defense/references/unslop.md`.

## 1. Restate

Restate the artifact per `references/in-your-own-words.md`: what it is, the decision it feeds, who would use it, and who pays for it or judges it. If any of these is unclear and the artifact does not answer it, ask the user one question before you go on.

If the problem has no standard name, run `references/reframe.md` and search with the terms it gives you.

If the text reads as machine-written filler, clean a private copy with `../defense/references/unslop.md` first, and attack the claims that are left. Padding often hides how little a draft commits to.

If the artifact is a `think-*.md` file, or one exists for it, load its evidence. The Rivals and Need angles start from that evidence, reopen it to check it, and spend their effort on what would disprove it.

## 2. Choose the depth

- **Quick**: the premises plus the two or three angles that bear most on the top premise. At most three subagents and about ten searches per angle. Use it for an early idea or when the user asks for speed.
- **Full**: every angle that applies. This is the default for a spec, a plan someone will build, or a hackathon entry.

State the depth you chose and why.

## 3. List the premises

Write every sentence that must be true for the artifact to work, the one it depends on most at the top, per `references/principle-attack-the-premise.md`. For each premise, write the observation that would come out differently if it were false, and assign it to the angle whose evidence settles it. A premise that no angle covers goes to a Premises worker, which runs its test directly.

## 4. Choose the angles

Run every angle that the artifact gives something to aim at. Leaving one out needs a reason, and the report states it.

| Angle | Run it when the artifact | Guide |
| --- | --- | --- |
| Premises | Has premises that no other angle covers | Step 3 |
| Rivals | Claims something is new, names competitors, or is a hackathon entry | `references/angle-rivals.md` |
| Need | Assumes that people want it | `references/angle-need.md` |
| Environment | Names a device, runtime, offline use, a memory or time limit, or a host platform | `references/angle-environment.md` |
| Motive | Answers a sponsor brief, a prize, or an employer's request | `references/angle-motive.md` |
| History | Changes an existing system | `references/angle-history.md` |
| Design | Describes a design that someone will build | `references/angle-design.md` |
| Numbers | States any figure: market size, votes, latency, cost | `references/principle-explain-the-number.md`, and `references/benchmark-checklist.md` for performance |

Every angle stops when three more searches or probes add nothing new, or when its premises are settled, whichever comes first. It reports where it stopped.

## 5. Fan out

Give each angle to its own subagent and start them all at once. Use the Agent tool in Claude Code, or the tool's own subagent feature elsewhere.

When the tool has no subagents, run the angles yourself in this order: Premises, Need, Rivals, Environment, Motive, History, Numbers, Design. Write each angle's result to `attack-<artifact-name>.<angle>.md` before you start the next, and keep only a three-line summary of it in your working notes.

Each brief holds the artifact's path, the premise list with the premises assigned to that angle, the path of the angle's guide, the evidence from a `think-*.md` file if there is one, and these instructions:

> Your job is to show that the artifact is wrong from this angle. Follow the guide to the end and run the test of every premise assigned to you. For each finding, give the premise or requirement it breaks, the artifact's own claim, and the proof: a link with its date, or a command with its output. Report nothing you did not open or run. An empty report is an acceptable answer.

Run the Design angle after the others finish, and hand it their findings. The design has to hold up against them.

## 6. Check every finding

1. Open each source again and run each command again, per `references/principle-prove-it-works.md`. Drop anything that does not repeat. Combine findings that have one cause.
2. Argue against each finding once, from the artifact's side, with a source or a run of your own. A finding that survives keeps its place. A finding that loses moves to Dropped, along with the argument that beat it.
3. Grade each finding by what it does to the person who uses the artifact or pays for it, per `references/principle-experience-first.md`.
   - **Kill**: a top premise is false, and no change within the artifact's scope saves it.
   - **Fix**: a requirement fails, and a change within scope repairs it.
   - **Note**: true, but no decision changes because of it.

## 7. Decide

A kill finding makes the verdict **kill**. The exception is when cutting the part it hits still leaves something worth shipping. Then the verdict is **fix**, and the cut is one of the fixes. Any fix finding makes the verdict **fix**. Otherwise the verdict is **ship**.

## Limits

Search, read, run probes in a container or sandbox, and build throwaway prototypes without asking. Ask first before anything that reaches another person or costs money, such as posting, writing to a sponsor or user, opening an account, buying API credit, or submitting an entry.

## Report

Save the report as `attack-<artifact-name>.md` next to the artifact, so **defense** can read it.

- **Verdict**: ship, fix, or kill, and the one or two findings behind it. Also the depth you ran.
- **Premises**: a table with each premise, its test, the angle that ran it, and whether it held, broke, or stayed untested, with the evidence.
- **Findings**: grouped as kill, fix, and note. Each has an id (`A1`, `A2`, and so on), its angle, the premise or requirement it breaks, its proof, and how the counterargument went.
- **Dropped**: for each angle, how many findings were dropped and why.
- **Skipped**: each angle you left out, and why.
- **Untested**: what no source or run could settle, and the cheapest way to settle it.

Write the report per `../defense/references/technical-writing.md`. Put the verdict first.
