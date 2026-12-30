---
type: Environment
title: "Cliffside Ascent"
description: "A steep, rocky cliffside tall enough to make traversal dangerous."
tags: [environment, tier-1, traversal]
status: stable
generated: { by: antigravity/gemini, at: "2026-12-26T15:58:00Z" }
sources:
  - id: dh-srd-2.0
    resource: "Daggerheart System Reference Document 2.0 (2026-08-25), p. 162"
    title: Daggerheart System Reference Document 2.0
    author: "team:darrington-press"
    last_modified: "2026-08-25T00:00:00Z"
x-dh-tier: 1
x-dh-environment-type: "Traversal"
x-dh-difficulty: 12
x-dh-impulses: ["Cast the unready down to a rocky doom", "draw people in with promise of what lies at the top"]
x-dh-potential-adversaries: ["Construct", "Deeproot Defender", "Giant Scorpion", "Glass Snake"]
x-dh-features:
  - { name: "The Climb", type: "Passive" }
  - { name: "Pitons Left Behind", type: "Passive" }
  - { name: "Fall", type: "Action" }
---

# Cliffside Ascent

**Tier 1 Traversal**

A steep, rocky cliffside tall enough to make traversal dangerous.

- **Impulses:** Cast the unready down to a rocky doom, draw people in with promise of what lies at the top
- **Difficulty:** 12
- **Potential Adversaries:** [Construct](../../../adversaries/tier-1/solo/construct.md), [Deeproot Defender](../../../adversaries/tier-1/bruiser/deeproot-defender.md), [Giant Scorpion](../../../adversaries/tier-1/bruiser/giant-scorpion.md), [Glass Snake](../../../adversaries/tier-1/standard/glass-snake.md)

## Features

### The Climb - Passive

Climbing up the cliffside uses a Progress Countdown (12). It ticks down according to the following criteria when the PCs make an action roll to climb:

- Critical Success: Tick down 3
- Success with Hope: Tick down 2
- Success with Fear: Tick down 1
- Failure with Hope: No advancement
- Failure with Fear: Tick up 1 When the countdown triggers, the party has made it to the top of the cliff.

*What strange formations are the stones arranged in? What ominous warnings did previous adventurers leave?*

### Pitons Left Behind - Passive

Previous climbers left behind large metal rods that climbers can use to aid their ascent. If a PC using the pitons fails an action roll to climb, they can mark a Stress instead of ticking the countdown up.

*What do the shape and material of these pitons tell you about the previous climbers? How far apart are they from one another?*

### Fall - Action

Spend a Fear to have a PC’s handhold fail, plummeting them toward the ground. If they aren’t saved on the next action, they hit the ground and tick up the countdown by 2. The PC takes 1d12 physical damage if the countdown is between 8 and 12, 2d12 between 4 and 7, and 3d12 at 3 or lower.

*How can you tell many others have fallen here before? What lives in these walls that might try to scare adventurers into falling for an easy meal?*
