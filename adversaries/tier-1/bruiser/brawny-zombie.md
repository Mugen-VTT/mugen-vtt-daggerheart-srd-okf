---
type: Adversary
title: "Brawny Zombie"
description: "A large corpse, decay-bloated and angry."
tags: [adversary, tier-1, bruiser]
status: stable
generated: { by: antigravity/gemini, at: "2026-12-26T15:35:00Z" }
sources:
  - id: dh-srd-2.0
    resource: "Daggerheart System Reference Document 2.0 (2026-08-25), p. 112"
    title: Daggerheart System Reference Document 2.0
    author: "team:darrington-press"
    last_modified: "2026-08-25T00:00:00Z"
x-dh-tier: 1
x-dh-adversary-type: "Bruiser"
x-dh-difficulty: 10
x-dh-thresholds: { major: 8, severe: 15 }
x-dh-hp: 7
x-dh-stress: 4
x-dh-attack-modifier: "+2"
x-dh-standard-attack: { name: "Slam", range: "Very Close", damage: "1d12+3 phy" }
x-dh-experiences: ["Collateral Damage +2", "Throw +4"]
x-dh-features:
  - { name: "Slow", type: "Passive" }
  - { name: "Rend Asunder", type: "Action" }
  - { name: "Rip and Tear", type: "Reaction" }
---

# Brawny Zombie

**Tier 1 Bruiser**

A large corpse, decay-bloated and angry.

**Motives & Tactics:** Crush, destroy, hail debris, slam

| Difficulty | Thresholds | HP | Stress |
| :--- | :--- | :--- | :--- |
| 10 | 8/15 | 7 | 4 |

- **ATK:** +2
- **Slam:** Very Close | 1d12+3 phy
- **Experience:** Collateral Damage +2, Throw +4

## Features

- **Slow - Passive:** When you spotlight the Zombie and they don’t have a token on their stat block, they can’t act yet. Place a token on their stat block and describe what they’re preparing to do. When you spotlight the Zombie and they have a token on their stat block, clear the token and they can act.
- **Rend Asunder - Action:** Make a standard attack with advantage against a target the Zombie has [Restrained](../../../core-mechanics/conditions.md#restrained). On a success, the attack deals direct damage.
- **Rip and Tear - Reaction:** When the Zombies makes a successful standard attack, you can mark a Stress to temporarily Restrain the target and force them to mark 2 Stress.
