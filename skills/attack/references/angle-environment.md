# Environment

Find out where the tool will really run, turn that into numbers, and prove the design fits by running it inside those numbers. A limit that nobody measured is a guess.

## Map it

Fill each row with a value and where it came from: the brief, the sponsor's rules, the users' own reports, or the platform's documentation. Write "unknown" instead of assuming a default.

- **Network**: always online, sometimes offline, behind a proxy, or fully cut off. Which hosts it can reach. Whether calls to a model API or a package registry are allowed.
- **Hardware**: CPU cores and type, memory, GPU or none, disk space, and battery.
- **Platform**: the operating system and its version, runtime versions, whether it runs in a container, and the sandbox rules of the host, such as Atlassian Forge, a browser extension, a phone, or an embedded system.
- **Host limits**: request timeouts, memory caps, payload sizes, rate limits, cold starts, and storage quotas. Cite the platform's documentation page with its date.
- **People and policy**: who installs it and with what permissions, data that must stay on the machine, language, and accessibility.
- **Time**: how long a user waits before giving up, and any deadline the host enforces.
- **Judging**: for a hackathon, the machine and network the judges will use, and how long they will spend on it.

## Set the budget

Turn the map into limits that pass or fail, each with its number and source. For example: "Cold start and first answer in under 20 seconds on 2 cores and 2 GB of memory, with no network." Next to each limit, name the features it could break. The two or three strictest limits drive the design.

## Probe

Prove the strictest limits by running code.

1. Build the smallest program that runs the real heavy step: loading the model, building the index, or handling the largest realistic input.
2. Run it inside the limit with what the machine offers, such as `docker run --memory=2g --cpus=2 --network=none`, `ulimit`, `taskset`, `tc` or a blocking proxy for a slow or missing network, or the platform's own emulator.
3. Record peak memory, elapsed time, and what failed. Run it at least five times and report the median and the range.
4. Check each number per `../../optimize/references/benchmark-checklist.md`. Above all, confirm that the work happened inside the limit and did not come from a warm cache or a skipped step.

Stop when each of the strictest limits has a pass or fail from a run, or a reason it cannot be run here.

If you cannot run the probe, work it out from published figures, such as model size against memory or tokens per second against the time limit. Mark that result as unproven.

## Return

The map with values and sources. The limits, strictest first. For each probe: the command, the numbers, the run count, the range, what bounded it, and pass or fail. Which features break which limits, with the cheapest change that fits, such as a smaller model, a prebuilt index, streamed output, or an offline fallback. The limits you could only estimate, with the run that would settle each.
