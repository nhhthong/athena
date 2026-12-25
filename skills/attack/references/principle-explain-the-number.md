# Explain the number

A number you measured is a claim about the world. Before you measure, and again before you trust, report, or act on the result, run these checks. They apply to speed, latency, throughput, cost, market size, and evaluation scores alike.

- **Decide what would change your mind.** Before the run, write down which result would change the decision, and how much the result moves between identical runs. If that movement is bigger than the effect you are looking for, you are done: there is no measurable effect.
- **Find the ceiling.** Ask why the result is not twice as good, and answer with the resource or code path that limits it. The answer comes from a profile or counters captured during a run. Reading the source and guessing is not an answer.
- **Rule out the impostors.** Write down everything else the number could reflect: failed requests, cached or skipped work, a code path that never executed, one side configured differently, random noise, or a component too small to matter. Then eliminate each one with evidence.
- **Report the context with the number:** how many runs, how widely they varied, and what limited them.

Performance numbers also go through `benchmark-checklist.md`. Web counts such as stars, votes, and views need one more question: could bots, a single very active account, or the vendor's own staff explain them? Evaluation scores need three more: did every run complete the task, does the gap survive other runs and other models, and does the scenario matter to anyone?
