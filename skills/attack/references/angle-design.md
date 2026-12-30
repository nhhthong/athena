# Design

Try to break the design two ways: by running it, and by building a better one.

## Break it

1. List what the design promises: each behavior, limit, and guarantee that it states or depends on.
2. For each promise, write the smallest check that would fail if the promise does not hold: a failing test, a script that reproduces the problem, or a prototype of the risky part. For a plan with no code yet, prototype the riskiest step or test it against the existing code.
3. Run each check and keep its exact command and output, per `principle-prove-it-works.md`. Keep each check in its own scratch folder or branch, so that checks do not interfere with each other.
4. Hold the design against the findings from the other angles: the environment's limits, the need sentence, and the rivals' gap. A design that ignores one of them has a finding.

Report a problem only if you ran something that shows it, or if the design conflicts with a finding that another angle proved. Cite that finding. Leave out matters of taste, such as naming or layout, and risks that only appear after some later change.

## Beat it

When the artifact commits to one approach that nobody compared with another, build the strongest alternative.

1. From the premises and the findings so far, write three to six criteria that a good answer must meet.
2. Per `principle-exhaust-the-design-space.md`, sketch two or three different designs, each as a rough prototype or a one-page outline, in separate folders.
3. Score the artifact's design and each alternative against the criteria, one criterion at a time.
4. If an alternative beats the artifact's design on the criteria, that is a finding. Report what the alternative does better and the evidence.

Stop when every promise has a check that passed or failed, and the comparison has a winner.

## Return

For each problem: the promise it breaks, the command, its output, and the output the promise requires. For the comparison: the criteria, the scores, and the winner, with the evidence.
