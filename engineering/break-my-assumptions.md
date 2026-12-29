# Break my assumptions

## Prompt

Find the most dangerous correctness assumptions in this project. Construct minimal valid input or programs that violate those assumptions, reproduce the failures, and fix them with regression tests.

Focus on silent wrong results, boundary conditions, invariants, composition, concurrency and state transitions. Treat passing tests as evidence, not proof of completeness. Trace the relevant code and existing tests before asserting defects. Verify the baseline behavior, re-run the reproducer after your fix, and run the relevant full gate. Separate confirmed bugs from hypotheses. Open narrow, review-ready PRs; do not make unrelated changes.
