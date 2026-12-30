---
type: Adversary
title: "Knight of the Realm"
description: "A decorated soldier with heavy armor and a powerful steed."
tags: [adversary, tier-2, leader]
status: stable
generated: { by: antigravity/gemini, at: "2026-12-26T15:35:00Z" }
sources:
  - id: dh-srd-2.0
    resource: "Daggerheart System Reference Document 2.0 (2026-08-25), p. 125"
    title: Daggerheart System Reference Document 2.0
    author: "team:darrington-press"
    last_modified: "2026-08-25T00:00:00Z"
x-dh-tier: 2
x-dh-adversary-type: "Leader"
x-dh-difficulty: 15
x-dh-thresholds: { major: 13, severe: 26 }
x-dh-hp: 6
x-dh-stress: 4
x-dh-attack-modifier: "+4"
x-dh-standard-attack: { name: "Longsword", range: "Melee", damage: "2d10+4 phy" }
x-dh-experiences: ["Ancient Knowledge +3", "High Society +2", "Tactics +2"]
x-dh-features:
  - { name: "Chevalier", type: "Passive" }
  - { name: "Heavily Armored", type: "Passive" }
  - { name: "Cavalry Charge", type: "Action" }
  - { name: "For the Realm!", type: "Action" }
---

# Knight of the Realm

**Tier 2 Leader**

A decorated soldier with heavy armor and a powerful steed.

**Motives & Tactics:** Run down, seek glory, show dominance

| Difficulty | Thresholds | HP | Stress |
| :--- | :--- | :--- | :--- |
| 15 | 13/26 | 6 | 4 |

- **ATK:** +4
- **Longsword:** Melee | 2d10+4 phy
- **Experience:** Ancient Knowledge +3, High Society +2, Tactics +2

## Features

- **Chevalier - Passive:** While the Knight is on a mount, they gain a +2 bonus to their Difficulty. When they take Severe damage, they’re knocked from their mount and lose this benefit until they’re next spotlighted.
- **Heavily Armored - Passive:** When the Knight takes physical damage, reduce it by 3.
- **Cavalry Charge - Action:** If the Knight is mounted, move up to Far range and make a standard attack against a target. On a success, deal 2d8+4 physical damage and the target must mark a Stress.
- **For the Realm! - Action:** Mark a Stress to spotlight 1d4+1 allies. Attacks they make while spotlighted in this way deal half damage.
