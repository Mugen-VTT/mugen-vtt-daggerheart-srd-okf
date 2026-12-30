---
type: Adversary
title: "Shambling Zombie"
description: "An animated corpse that moves shakily, driven only by hunger."
tags: [adversary, tier-1, standard]
status: stable
generated: { by: antigravity/gemini, at: "2026-12-26T15:35:00Z" }
sources:
  - id: dh-srd-2.0
    resource: "Daggerheart System Reference Document 2.0 (2026-08-25), p. 113"
    title: Daggerheart System Reference Document 2.0
    author: "team:darrington-press"
    last_modified: "2026-08-25T00:00:00Z"
x-dh-tier: 1
x-dh-adversary-type: "Standard"
x-dh-difficulty: 10
x-dh-thresholds: { major: 4, severe: 6 }
x-dh-hp: 4
x-dh-stress: 1
x-dh-attack-modifier: "+0"
x-dh-standard-attack: { name: "Bite", range: "Melee", damage: "1d6+1 phy" }
x-dh-features:
  - { name: "Too Many to Handle", type: "Passive" }
  - { name: "Horrifying", type: "Passive" }
---

# Shambling Zombie

**Tier 1 Standard**

An animated corpse that moves shakily, driven only by hunger.

**Motives & Tactics:** Devour, hungry, mob enemy, shred flesh

| Difficulty | Thresholds | HP | Stress |
| :--- | :--- | :--- | :--- |
| 10 | 4/6 | 4 | 1 |

- **ATK:** +0
- **Bite:** Melee | 1d6+1 phy

## Features

- **Too Many to Handle - Passive:** When the Zombie is within Melee range of a creature and at least one other Zombie is within Close range, all attacks against that creature have advantage.
- **Horrifying - Passive:** Targets who mark HP from the Zombie’s attacks must also mark a Stress.
