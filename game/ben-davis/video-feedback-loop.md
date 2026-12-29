# Playtest footage as a bug report

Inspired by [Ben Davis's December 23, 2026 dungeon workflow](https://x.com/davis7/status/2135591105911758993). He described routing his own recorded playthrough through an implementing agent and a separate video-reviewing agent. This is an adapted prompt, not his exact wording.

## Prompt

Use the attached unedited gameplay recording as evidence. Ask an independent reviewer with video understanding to watch it from start to finish, without first telling them what the implementation was intended to do. Supply the game's brief and controls separately, and include the player's own notes after the first viewing.

Create a timestamped issue table: what the viewer sees or hears, what the player appears to be trying to do, why an interaction might be confusing or tedious, likely severity, and a way to reproduce the observation. Separate confirmed visible problems from inferred causes. Include positive observations so we preserve what already works.

Compare the review with my notes and inspect the implementation to confirm causes. Fix the highest-impact problems, then record the same route with equivalent inputs and settings. Have the reviewer compare the before and after without relying on the change description. Repeat for remaining meaningful issues within the supplied budget. If video or audio cannot be inspected, say so and use screenshots, input traces or a human playtest instead. Do not equate an agent's impressions with human playtesting.
