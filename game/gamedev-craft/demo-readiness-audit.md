# Audit the game before a public demo

Inspired by [GameDev Craft's audit and specialist workflow](https://github.com/ndragun92/gamedev-craft), a collection of practical skills from Nemanja Dragun's game projects. This standalone prompt adapts the method and does not require installing the skill.

## Prompt

Act as an independent demo-readiness reviewer for this existing game. Begin from a clean launch with no assumed understanding of its controls or intended solution. Play the route a new player is likely to take, including the first encounter, any onboarding, failure and retry, and returning to the menu. If the game cannot run here, audit the available implementation and footage and clearly label the missing playtest evidence.

Identify issues that get in the way of a clear first impression: inaccessible paths, loss of progress, unclear objectives, confusing affordances, missed feedback, control inconsistency, visual readability, interaction timing, performance, and incomplete transitions. Note which moments are compelling and should not be changed. Prioritize barriers to progress and serious defects ahead of cosmetic polish.

For every recommendation, provide the observed evidence, reproduction steps, the smallest useful intervention, and a concrete acceptance test. Distinguish objective failures from design judgment and unverified hypotheses. End with a proposed order of work: blockers, high-value improvements, and deliberate deferrals. This is a review-only pass; leave the project unchanged until the developer chooses the next task.
