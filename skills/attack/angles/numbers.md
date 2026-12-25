# Numbers

Check a number before you trust it, report it, or act on it. That covers speed, memory, cost, market size, votes, and evaluation scores.

1. **Decide first.** Before you measure, write the decision the number feeds and the result that would change it.
2. **Repeat it.** Measure at least five times, and alternate the sides you compare so that warm-up and caching favor neither. Report the median and the range. A difference smaller than the spread between runs is no difference.
3. **Check that the work happened.** Count errors and check that the output is correct, not only present. A fast result can be a rejected request, a cached answer, or code that never ran.
4. **Name the bound.** Say what stops the number from being twice as good: a CPU core, the disk, the network, a lock, or a setting. Find it from a profile or from counters taken during a run, not from reading the code.
5. **Check it against physical limits.** Compare it with disk speed, network bandwidth, and the cores available. A result past a physical limit measured something else.
6. **Check that it matters.** Measure the whole path a user waits for, with realistic data. A part that takes 5% of the time can save at most 5%.
7. **Keep the context with the number**: the run count, the range, the bound, and the machine.

For a count from the web, such as votes, stars, or views, ask what else could produce it: bots, one very active user, the vendor's own staff, or a page that counts the same person twice.

Call the result inconclusive when you cannot name the bound, when one side ran with different settings from production, or when you could not do steps 3 and 7.
