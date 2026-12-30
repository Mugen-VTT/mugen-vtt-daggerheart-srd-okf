---
type: Adversary
title: "Basilisk"
description: "A six-legged monitor lizard that has the head of a vulture, a spiked backbone, and a petrifying gaze."
tags: [adversary, tier-2, standard]
status: stable
generated: { by: antigravity/gemini, at: "2026-12-26T15:35:00Z" }
sources:
  - id: dh-srd-2.0
    resource: "Daggerheart System Reference Document 2.0 (2026-08-25), p. 115"
    title: Daggerheart System Reference Document 2.0
    author: "team:darrington-press"
    last_modified: "2026-08-25T00:00:00Z"
x-dh-tier: 2
x-dh-adversary-type: "Standard"
x-dh-difficulty: 14
x-dh-thresholds: { major: 8, severe: 19 }
x-dh-hp: 4
x-dh-stress: 4
x-dh-attack-modifier: "+1"
x-dh-standard-attack: { name: "Jaws & Claws", range: "Melee", damage: "2d6+4 phy" }
x-dh-features:
  - { name: "Petrify", type: "Action" }
  - { name: "CRONCH!", type: "Action" }
---

# Basilisk

**Tier 2 Standard**

A six-legged monitor lizard that has the head of a vulture, a spiked backbone, and a petrifying gaze.

**Motives & Tactics:** Move slow and steady, savor petrified prey, turn everyone to stone, watch and wait

| Difficulty | Thresholds | HP | Stress |
| :--- | :--- | :--- | :--- |
| 14 | 8/19 | 4 | 4 |

- **ATK:** +1
- **Jaws & Claws:** Melee | 2d6+4 phy

## Features

- **Petrify - Action:** Spend a Fear to force a PC within Far range to make an Instinct Reaction Roll. On a success, the target marks a Stress. On a failure, the target becomes Stiff. If the target is already Stiff, they become Petrified. While Stiff, the PC must mark a Stress each time they act until they take a rest or the Basilisk is defeated. While Petrified, the PC can’t act. The Petrified condition can be cleared only by applying Basilisk saliva to the target.
- **CRONCH! - Action:** Mark a Stress to have the Basilisk chomp down on a Petrified PC within Melee range. The target must make a death move.
