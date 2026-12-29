# Delete complexity

## Prompt

Find architectural complexity that no longer earns its keep. Prove what can be removed or unified without sacrificing functionality, performance, correctness, or security. Implement the strongest simplification.

Look for duplicate paths, awkward state synchronization, unnecessary indirection, stale abstractions and redundant configuration. Compare the real behavior of the old and new implementations with existing and targeted regression tests. Measure impact on build time, runtime, memory and maintainability as relevant. Favor genuine simplification over shifting complexity elsewhere. Preserve public behavior unless an intentional breaking change has been approved. Open focused PRs with the reasoning, measurements and limits.
