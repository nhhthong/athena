# Benchmark checklist

Go through this list every time you produce a performance number: a before and after comparison, a suspected regression, or a choice between libraries or settings. Each answer comes from a run you did, not from what the code looks like it should do.

If the user only wants a rough figure, a single run will do. Still answer questions 4 and 7, and say that you ran it once. A decision between options always needs the full list.

## Before the first run

- Draft the exact sentence you hope to report, numbers included, for example "export finishes 30% sooner at the median on a 60,000-row file". Every question below tests that sentence.
- Open the measurement script and note what is inside the timer, what it counts, and what it leaves out.
- Run `uptime` to see the load and `nproc` to see the core count. If another process is busy and you cannot stop it, interleave the two sides so both suffer the same interference, and mention it in the report.

## Seven questions

1. **What caps it?** Find the resource that stops the result from doubling. Profile in a separate run, because profiling slows things down. Check per-process CPU, a language profiler, time spent waiting on I/O, and system call counts, and tie the hottest spot to a line of code. Make sure the tool generating load is not the thing that saturates.
2. **Are both sides configured like production?** Same release build, flags, versions, data, connection pools, and cache warmth as the real system. A side left on default settings means you compared configurations. Fix the configuration and run again before you name a winner.
3. **Is it physically possible?** Divide bytes by seconds and compare with disk and network speed. Multiply operations per second by the cost of one operation and compare with the cores you have. Speeding up a piece that takes a tenth of the time can save at most about a tenth. Anything beyond those limits measured something other than the work.
4. **Did anything fail?** Count errors and non-success responses, and check that the output is right, not just present. Fast results are often rejections. Slow ones are often retries and timeouts.
5. **Can you get it again?** Run each side five or more times, alternating between them so that warm-up and caching help neither. Report the median and the range. When the gap is smaller than the range, there is no measurable difference.
6. **Does the user notice?** Measure the whole path a user waits through, with realistic data and concurrency, and give the micro result as a share of that whole.
7. **Did the work run at all?** Confirm that the timed region really did the work: the request reached the server, the rows landed in the database, and something read the result. Unawaited promises, unread generators, and results the compiler can throw away all produce numbers for nothing.

## Writing it up

- Open with the verdict: faster, slower, no measurable difference, or inconclusive.
- Then the number with its unit, the run count, the range, and what capped it, for example: "median dropped from 41 ms to 33 ms over 7 runs per side, range 32 to 35 ms after the change, capped by JSON parsing on a single core."
- The verdict is inconclusive when you could not find the cap, when one side was not configured like production, or when questions 4 or 7 went unanswered. Say which gap applies.
