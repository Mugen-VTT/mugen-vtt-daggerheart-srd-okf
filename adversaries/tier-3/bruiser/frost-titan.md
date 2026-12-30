---
type: Adversary
title: "Frost Titan"
description: "A blue-skinned goliath who has rimed hair and wears trophies of past battles."
tags: [adversary, tier-3, bruiser]
status: stable
generated: { by: antigravity/gemini, at: "2026-12-26T15:35:00Z" }
sources:
  - id: dh-srd-2.0
    resource: "Daggerheart System Reference Document 2.0 (2026-08-25), p. 136"
    title: Daggerheart System Reference Document 2.0
    author: "team:darrington-press"
    last_modified: "2026-08-25T00:00:00Z"
x-dh-tier: 3
x-dh-adversary-type: "Bruiser"
x-dh-difficulty: 17
x-dh-thresholds: { major: 22, severe: 40 }
x-dh-hp: 10
x-dh-stress: 4
x-dh-attack-modifier: "+7"
x-dh-standard-attack: { name: "Dual Axes", range: "Very Close", damage: "3d10+2 phy" }
x-dh-experiences: ["Cold +3", "War +3"]
x-dh-features:
  - { name: "Relentless (2)", type: "Passive" }
  - { name: "War Horn", type: "Action" }
  - { name: "Bull Rush", type: "Action" }
  - { name: "Cleaving Strike", type: "Reaction" }
  - { name: "Trophy Hunter", type: "Reaction" }
---

# Frost Titan

**Tier 3 Bruiser**

A blue-skinned goliath who has rimed hair and wears trophies of past battles.

**Motives & Tactics:** Claim trophies, raid and pillage, test mettle

| Difficulty | Thresholds | HP | Stress |
| :--- | :--- | :--- | :--- |
| 17 | 22/40 | 10 | 4 |

- **ATK:** +7
- **Dual Axes:** Very Close | 3d10+2 phy
- **Experience:** Cold +3, War +3

## Features

- **Relentless (2) - Passive:** The Titan can be spotlighted up to two times per GM turn. Spend Fear as usual to spotlight them.
- **War Horn - Action:** Mark a Stress to force each PC within Far range to succeed on a Presence Reaction Roll or mark a Stress and become [Vulnerable](../../../core-mechanics/conditions.md#vulnerable) until after the next attack against them.
- **Bull Rush - Action:** Mark a Stress to move up to Close range and make an attack roll against a target within Melee range. On a success, deal 4d10+2 physical damage and knock the target back to Close range.
- **Cleaving Strike - Reaction:** When a PC marks HP from the Titan’s standard attack, you can mark a Stress to force another PC within Very Close range who the attack would have succeeded against to mark the same number of HP.
- **Trophy Hunter - Reaction:** When the Titan defeats a PC, the Titan takes the PC’s most valuable possession as a trophy.
