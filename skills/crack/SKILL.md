---
name: crack
description: "Use for /crack, athena:crack, 'I am stuck on this', 'nothing we tried works', 'is this even possible', or a hard technical or algorithmic problem with no known way in. Restates it, builds a checker, solves small cases, looks for a known twin, tries different routes, and attacks its own answer. Returns a checked solution, a proof that it cannot be done, or the exact point that is still open."
disable-model-invocation: true
---

# Crack

Solve a problem that has no known way in. An answer counts only when a checker or a proof confirms it. "I could not solve it, and here is where it stops" is a valid result. A confident wrong answer is not.

Follow `../attack/references/evidence-rules.md` for anything you look up or run. If a method already works and only a number has to improve, start with **optimize**, and come here when it stalls far from the bound.

## 1. State the problem

Write what is given, what is wanted, what has to hold, and the size of real inputs. Then write what would count as solved, in a form that something can check. Separate the constraints that are truly fixed from those that are only habit. Ask one question if the goal is unclear.

## 2. Learn from the failures

List what was tried and exactly where each try broke. If there is no failing case, build the smallest one. Write the belief that all of them share. Design one test whose result would differ if that belief were false, and run it as soon as step 3 gives you a checker, before you try a new idea. Often the belief is the problem.

## 3. Build the checker and the small cases

1. Write a checker that accepts a right answer and rejects a wrong one. Show it doing both. It shares no code with the solution, so that one mistake cannot hide in both. When the answer is a proof, the checker is a reader who tests each step.
2. Solve the smallest cases by brute force or by hand. Grow them until a pattern shows or the method breaks.
3. Keep these answers. Every later idea has to match them.

## 4. Look for a known twin

Search for the problem under its standard name. If it has none that you can find, use `../attack/references/reframe.md`. Look for problems of the same shape in other fields too. Check whether it is known to be impossible or known to be hard to compute. If it is, do not fight the result. Change the question instead: a special case, an approximate answer, a smaller input, or a weaker guarantee. Say which one you gave up.

Check that the conditions of a known result hold here before you use it. Cite the paper, or a survey that states the conditions. If a known method fits, use it and go to step 6. If the problem is proven impossible, go to the report.

## 5. Try different routes

Pick two or three routes that differ in kind, not in detail:

- Reduce it to a solved problem.
- Change the representation, such as a graph, a table of states, or an equation.
- Work backward from the answer.
- Find what never changes, and use it to rule cases out.
- Drop one constraint, solve that, and then put it back.
- Split it into parts, and solve the hardest part first.

For each route, write the first step that could kill it, and do that step first. Give each route to its own subagent with the problem, the checker, and the small cases, but not the other routes. Without subagents, take them in turn, and limit the time for each.

When every route dies at the same place, go back to step 2 with that fact.

## 6. Attack the answer

- Run it against brute force on every input up to the largest size where that is practical, and then on many random inputs of the largest sizes that brute force can still solve.
- Try the edges: empty, one, largest, equal, negative, and repeated.
- Search for one counterexample as if you were paid for it.
- Run it at the real size, and measure time and memory.
- For a proof, have a fresh subagent look for the first step that does not follow. Without subagents, reread it step by step, and report that nobody else checked it.

Fix what breaks, and run all of it again.

## Report

Start with one of these results, and never claim more than was checked.

- **Solved, proved**: the solution, and a proof that covers every valid input. A problem with a single input also counts when the checker confirms everything that was asked.
- **Solved, tested**: the solution, why it should work in a few sentences, the checks it passed, and the input sizes they covered. Say that no proof exists and that an untested input may still break it. Passing tests never make it **proved**.
- **Solved in part**: what holds, and under which extra conditions.
- **Not possible**: the proof, or the source of the known result, and the closest thing that is possible.
- **Open**: the smallest case that still fails, what was ruled out, and the most promising next step.

Then list the routes that failed with the reason for each, and the command that runs the checker.
