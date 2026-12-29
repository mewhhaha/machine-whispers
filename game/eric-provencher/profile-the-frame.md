# Profile the frame

Inspired by [Eric Provencher's December 15, 2026 game optimization advice](https://x.com/pvncher/status/2132941147471253768), which identifies rendering and allocation costs worth investigating. This is an adapted prompt.

## Prompt

Find the performance bottlenecks in this game on representative target hardware and scenes. Capture a baseline with CPU/GPU timings, frame-time percentiles, memory usage, draw calls, visible primitive counts, allocation spikes and the worst observed stutters. Separate cold loading and shader compilation from steady-state rendering and simulation.

Investigate the expensive paths that actually appear in the profiles: fragment shader work, overlapping surfaces and transparency, unnecessary visibility work, draw submission, batching, repeated allocations, physics, AI and streaming. Build small instrumentation tools when the existing profiler cannot explain a bottleneck. Rank opportunities by frame-time impact, implementation effort and gameplay risk.

Implement the highest-confidence improvements one at a time, replaying the same recorded input and camera route after each. Check image quality, animation, collision, visible content, gameplay timing and deterministic results where required. Compare worst-case scenes as well as a simple baseline. Avoid masking lag by lowering visual quality or simulation fidelity unless explicitly approved. Report before/after distributions and exact hardware, settings, build and test commands; reject noisy or unproven wins. Deliver a focused tested PR.
