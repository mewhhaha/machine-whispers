# Convert agent failures into evals

Adapted from [Theo's agent evaluation prompt](https://x.com/theo/status/2136193760891724100). For original wording, see the [source index](original-sources.md).

## Prompt

Review repeated mistakes made while working on this repository: incorrect assumptions, ineffective fixes, misleading benchmarks, flaky tests, and failures that resurfaced after earlier changes.

Turn the most consequential recurring failures into small, deterministic evaluations or regression fixtures. Each should distinguish the incorrect behavior from the desired behavior and fail for the right reason. Include both positive and negative controls. Make it easy for the next agent to reproduce the issue and check a proposed fix without repeating the entire investigation.

Integrate the useful checks into the existing workflow without bypassing or bloating its core gates. Demonstrate that they catch known mistakes, avoid false positives, and reduce turnaround. Open focused PRs with concrete evidence and document any remaining gaps.
