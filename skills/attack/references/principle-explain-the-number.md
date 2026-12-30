# Explain the number

A number is a claim about the world. Check it before you trust it, report it, or act on it. The checks depend on whether you measured the number or read it somewhere.

## Numbers you measured

These apply to speed, latency, throughput, cost, and evaluation scores from your own runs. Start before you measure.

- **Decide what would change your mind.** Before the run, write down which result would change the decision, and how much the result moves between identical runs. If that movement is bigger than the effect you are looking for, you are done: there is no measurable effect.
- **Find the ceiling.** Ask why the result is not twice as good, and answer with the resource or code path that limits it. The answer comes from a profile or counters captured during a run. Reading the source and guessing is not an answer.
- **Rule out the impostors.** Write down everything else the number could reflect: failed requests, cached or skipped work, a code path that never executed, one side configured differently, random noise, or a component too small to matter. Then eliminate each one with evidence.
- **Report the context with the number:** how many runs, how widely they varied, and what limited them.

Performance numbers also go through `benchmark-checklist.md`. Evaluation scores need three more questions: did every run complete the task, does the gap survive other runs and other models, and does the scenario matter to anyone?

## Numbers you read

These apply to revenue, prices, market size, stars, votes, views, installs, and ranks from a page. You cannot profile them, so do not pretend to.

- **Say what it counts.** Give the source's own definition, the period, the link, and the date you opened it.
- **Say who produced it and how.** A payment provider's record is stronger than a founder's post. Use a market size only when its source gives a method.
- **Name the known error.** Give the margin that the source admits, or write "not stated".
- **Name what could distort it:** bots, one very active account, the vendor's own staff, or a promotion. You do not have to rule each one out. Say whether the decision still holds if the number is half as large.
- **Look for a second source** when a top premise or a rank depends on the number. If there is none, say that it rests on one source.
