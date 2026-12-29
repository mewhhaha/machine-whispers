# Audit time lost

Adapted from Theo's [compute audit](https://x.com/theo/status/2136193755938222190) and [tool-call audit](https://x.com/theo/status/2136193757372686745). For original wording, see the [source index](original-sources.md).

## Prompt

Investigate where time is actually lost in this project, from editing through building, testing, debugging and reviewing a change. Profile representative tasks rather than guessing.

Break down wall time, CPU utilization, peak memory, filesystem and network waits, unnecessary tool calls, duplicated computation, and slow or serial stages. Use traces, profiling, and small instrumentation tools if necessary. Identify the largest avoidable costs and rank opportunities by measured impact, difficulty, and risk.

Implement the highest-confidence improvements. Compare the same workloads before and after, including cold and warm runs where relevant. Keep correctness, diagnostics, tests, and security guarantees intact. Open focused, tested PRs with reproducible measurements, and report which suspected bottlenecks were not actually significant.
