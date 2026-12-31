---
name: attack
description: "Use for /attack, athena:attack, 'attack this spec', 'tear this plan apart', 'red-team this idea', 'should we ship this', or before you commit to a spec, plan, idea, or hackathon entry. Treats the artifact as wrong until proven otherwise, tests its premises against the law or event rules, rivals, real demand, the business case, the environment, and the design, and returns ship, fix, unproven, or kill."
disable-model-invocation: true
---

# Attack

Treat the artifact as wrong and set out to show where. A finding counts only when a page you opened or a command you ran in this session backs it. Leave the fixes to **defense**.

Read `references/frame.md` and `references/evidence-rules.md` first. Read the other files only when a step names them.

## 1. Frame and restate

If the user did not ask for this skill by name, say what it would do and wait for a yes.

Settle the frame per `references/frame.md`, and read the mode file it names. In your own words, say what the artifact is, what decision it feeds, who uses it, and who pays for it or judges it. Ask one question if any of these is unclear.

If the problem has no standard name, use `references/reframe.md`. If a `think` file exists for the artifact, load its evidence and look for what would disprove it. Attack one idea at a time.

## 2. List the premises

Write every sentence that must be true for the artifact to work, the most important first. Mark as **top** the one to three that sink it if false. For each, write the observation that would come out differently if it were false, and assign it to an angle.

## 3. Choose the depth

- **Quick**: Rules plus at most three other angles that bear on the top premises. At most 40 searches in all.
- **Full**: every angle that applies. At most 120 searches in all.

The mode file sets the default. For an internal tool, use quick for an idea and full for a spec. The user's wish wins. Say which depth you chose and why.

## 4. Choose the angles

| Angle | Run it when the artifact | Guide in `references/` |
| --- | --- | --- |
| Rules | Will be published, sold, or submitted, has a brief, or handles other people's data | `angle-rules.md` |
| Need | Assumes that people want it | `angle-need.md` |
| Viability | Needs people to pay for it or keep using it | `angle-viability.md` |
| Rivals | Claims something new, names competitors, or is a hackathon entry | `angle-rivals.md` |
| Environment | Depends on a device, runtime, host platform, or resource limit | `angle-environment.md` |
| Motive | Answers a sponsor, a prize, or an employer | `angle-motive.md` |
| History | Changes an existing system | `angle-history.md` |
| Numbers | States a figure | `numbers.md` |
| Premises | Has premises no other angle covers | None. Run the test from step 2. |
| Design | Describes a design someone will build | `angle-design.md` |

Leaving one out needs a reason in the report.

## 5. Fan out

Do the access check in `references/access.md`. Then start one subagent for each angle except Design, all at once. When all of them have finished, start Design with the paths of their result files.

Each brief holds the frame, the paths of the artifact and of the user's brief, the premises assigned to the angle, the access result, the angle's share of the searches, the full paths of its guide and of `references/evidence-rules.md`, the full path of its result file, any evidence from the `think` file, and this text:

> Show that the artifact is wrong from this angle. Follow the guide and the evidence rules, and read no other file of this skill unless they name it. For each finding, give the premise or requirement it breaks, the artifact's own words, and the proof. Mark each premise as held, broke, or untested. Finding nothing is acceptable, but it does not mean that a premise held. Stop when your premises are settled, when three more searches add nothing, or when your searches are used up. Write the full result to the result file, with the quote and link, or the command and output, behind each mark. Return the path, the findings, the marks, and the blocked sources.

The result file is `attack-<name>.<angle>.md`, next to the artifact. If a subagent cannot write files, save what it returns there yourself.

Without subagents, run the angles yourself in the order of the table. Write each result to its result file, and keep three lines of it in mind.

## 6. Check every finding

1. Combine findings with one cause. Grade each by its effect on the person who uses, pays for, or judges the artifact. The mode file adds conditions.
   - **Kill**: a top premise is false or a blocking rule cannot be met, and no change or cut within scope leaves something worth shipping.
   - **Fix**: a change or cut within scope repairs it. Name it.
   - **Note**: true, but it changes no decision.

   Within scope means that the user, the problem, the brief, and the time left stay the same.
2. For each kill and fix finding, and for each top premise marked **held**, open the source or run the command once more yourself. Drop a finding that does not repeat or fails the evidence rules. Mark a top premise **untested** if its proof does not repeat, fails the evidence rules, or does not show what the premise says. If the proof shows the opposite, that is a finding.
3. Argue against each kill and fix finding once, from the artifact's side, with proof. Drop the ones that lose.
4. Mark the premises again. One whose finding was dropped is **held** if the counterargument proved it, and **untested** if not.

## 7. Decide

Take the first that applies.

1. **Kill**: a kill finding stands.
2. **Unproven**: a top premise is untested, or a rule that could block the artifact is unknown.
3. **Fix**: a fix finding stands.
4. **Ship**: every top premise held on evidence that passed step 6.

## Report

Save it as `attack-<name>.md` next to the artifact. Write it per `../defense/references/technical-writing.md`.

- **Verdict**, the findings or open premises behind it, and the depth.
- **Artifact**: its path, one paragraph on what it is, and the paths of its brief and `think` file. Then the frame.
- **Premises**: each with its test, its angle, its mark, the evidence, and the path of the result file.
- **Rules**: the table from that angle.
- **Findings**: kill, fix, then note. Each has an id (`A1`), its proof, and how the counterargument went.
- **Dropped** findings and **skipped** angles, with reasons.
- **Open**: what is untested and the cheapest test for each, then the blocked sources with what would open them, then the rejected ones.
- **Next**: the first that applies, with its exact command.
  1. **Kill**: attack the next `think` file, or run **think** again.
  2. An unmet mandatory rule in a hackathon entry or in something already built: what to change and by when, the test of any untested top premise, and then **attack** again.
  3. **Unproven**: correct any fix finding in the artifact, run the test, and then **attack** with its result.
  4. A fix in something already built: the change, and then **attack** again.
  5. Otherwise: **defense** with this report.
