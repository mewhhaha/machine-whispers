# Hunt for step-change speedups

Adapted from [Theo's 10× win hunt](https://x.com/theo/status/2136193758953976207). For original wording, see the [source index](original-sources.md).

## Prompt

Assume there is still a surprisingly large performance opportunity in this system. Investigate it rather than settling for tiny, obvious optimizations.

Explore distinct approaches independently: better algorithms or data structures, avoiding work, specialization, batching, memory layout, concurrency, and eliminating boundaries. Do not prescribe a particular implementation before measuring the problem. Use independent experiments or agents when useful, and compare their results on the same baseline.

Aim for order-of-magnitude improvements on meaningful workloads, but do not manufacture a 10× result. Measure total runtime as well as the improved phase, peak memory, output equivalence, and performance on small inputs or fewer CPUs. Test the strongest viable approach, explain tradeoffs and rejected ideas, and open a review-ready PR only for a substantiated improvement.
