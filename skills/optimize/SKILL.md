---
name: optimize
description: "Use for /optimize, athena:optimize, 'make this faster', 'cut the cost', 'use less memory', 'find the best schedule', 'raise this score', or any problem with a number to improve under constraints. Measures a baseline, works out how good the result could get, changes one thing at a time, and proves the gain. Not for finding why something broke or got slower after a change."
disable-model-invocation: true
---

# Optimize

Improve one number without breaking anything else, and prove it. A gain counts only when a run shows it, the constraints still hold, and it is larger than the noise.

Follow the safety section of `../attack/references/evidence-rules.md`. If nobody knows how to solve the problem at all, use **crack**.

If the number depends on how people behave and there is no data, such as a price that maximizes revenue, say so and return a plan for a test instead of an optimum.

## 1. State the problem

Write these down, and ask one question for what is missing:

- **Objective**: the number, its unit, the direction, and the target. With two objectives, choose one and turn the other into a limit.
- **Constraints**: what has to stay true, each with a check that can fail.
- **Levers**: what may change, and what may not.
- **Workload**: the real inputs, or a sample that has their size and shape. Set some aside for step 6, unless there is only one instance.
- **Budget**: time and money to spend.

## 2. Measure the baseline

Write one command that runs the workload, prints the objective, and checks every constraint. Run it at least five times, and record the median and the range. The range is the noise. If all five results are identical, one run is enough for each later measurement. If the baseline is too slow at full size, measure it at three smaller sizes, extrapolate, and label the figure as an estimate. Compare the output at the largest size it can finish. For speed, memory, or throughput, follow `references/benchmark-checklist.md`.

For a problem of choice, such as a schedule, a route, a packing, or an allocation, also score the current way and a simple greedy answer.

## 3. Find the bound

Work out the best result that is possible, so you know when to stop.

- **A running system**: the share of the total that each part takes, and the limits of disk, network, and processor. Removing a part that takes a tenth of the time saves at most a tenth.
- **A problem of choice**: drop the hardest constraint and solve what is left. Its answer is a bound for the real one.
- **A score or a cost**: the best published result on the same data, or the price of the work that cannot be avoided.

If the target is beyond the bound, stop and say so. Offer a constraint to relax.

## 4. Find the biggest lever

- **A running system**: profile it. Work on the largest share first. Not doing the work beats doing it faster: remove, cache, batch, then rewrite.
- **A problem of choice**: name its standard form first, such as assignment, flow, knapsack, or routing. Try an existing exact solver before you write your own search. If none is installed, ask before you install one. If it is too slow or missing, use greedy plus local search, and report the gap to the bound.
- **A score**: study the worst cases, and group them by cause.

Look up the current documentation of any library or solver you use.

## 5. Change one thing at a time

For each try, write what you expect and why. Make the change on its own branch or copy, and run the command from step 2. Keep it only if the gain is larger than the noise and every constraint holds. If the ranges overlap, run more alternating pairs before you decide. Otherwise undo it. Log every try, kept or not.

Stop at the first of these: the target is met and the user did not ask for the best possible, the result is at the bound or within a gap the user accepts, three tries in a row gain nothing, or the budget is used up. If the tries gain nothing while the bound is still far away, offer **crack**.

## 6. Prove it

Run the baseline and the final version in turn, on the inputs you set aside. For a problem of choice, check the answer with code that shares nothing with the solver. Measure what the user notices, from start to end. Remove kept changes that no longer earn their complexity.

## Report

- The result in one sentence: before, after, unit, range, and run count.
- The bound, and how far the result is from it.
- The log of tries, with what each one gained.
- What it cost in complexity, money, or a constraint that got tighter.
- The command that repeats the measurement, and the next lever if there is one.
