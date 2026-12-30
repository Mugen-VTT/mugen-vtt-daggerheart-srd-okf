---
type: Adversary
title: "Kraken"
description: "A legendary beast of the sea, bigger than the largest galleon, with sucker-laden tentacles and a terrifying maw."
tags: [adversary, tier-4, solo]
status: stable
generated: { by: antigravity/gemini, at: "2026-12-26T15:35:00Z" }
sources:
  - id: dh-srd-2.0
    resource: "Daggerheart System Reference Document 2.0 (2026-08-25), p. 153"
    title: Daggerheart System Reference Document 2.0
    author: "team:darrington-press"
    last_modified: "2026-08-25T00:00:00Z"
x-dh-tier: 4
x-dh-adversary-type: "Solo"
x-dh-difficulty: 20
x-dh-thresholds: { major: 35, severe: 70 }
x-dh-hp: 11
x-dh-stress: 8
x-dh-attack-modifier: "+7"
x-dh-standard-attack: { name: "Tentacles", range: "Close", damage: "4d12+10 phy" }
x-dh-experiences: ["Swimming +3"]
x-dh-features:
  - { name: "Relentless (3)", type: "Passive" }
  - { name: "Many Tentacles", type: "Passive" }
  - { name: "Grapple and Drown", type: "Action" }
  - { name: "Boiling Blast", type: "Action" }
  - { name: "Momentum", type: "Reaction" }
---

# Kraken

**Tier 4 Solo**

A legendary beast of the sea, bigger than the largest galleon, with sucker-laden tentacles and a terrifying maw.

**Motives & Tactics:** Consume, crush, drown, grapple

| Difficulty | Thresholds | HP | Stress |
| :--- | :--- | :--- | :--- |
| 20 | 35/70 | 11 | 8 |

- **ATK:** +7
- **Tentacles:** Close | 4d12+10 phy
- **Experience:** Swimming +3

## Features

- **Relentless (3) - Passive:** The Kraken can be spotlighted up to three times per GM turn. Spend Fear as usual to spotlight them.
- **Many Tentacles - Passive:** While the Kraken has 7 or fewer marked HP, they can make their standard attack against two targets within range.
- **Grapple and Drown - Action:** Make an attack roll against a target within Close range. On a success, mark a Stress to grab them with a tentacle and drag them beneath the water. The target is [Restrained](../../../core-mechanics/conditions.md#restrained) and [Vulnerable](../../../core-mechanics/conditions.md#vulnerable) until they break free with a successful Strength Roll or the Kraken takes Major or greater damage. While [Restrained](../../../core-mechanics/conditions.md#restrained) and [Vulnerable](../../../core-mechanics/conditions.md#vulnerable) in this way, a target must mark a Stress when they make an action roll.
- **Boiling Blast - Action:** Spend a Fear to spew a line of boiling water at any number of targets in a line up to Far range. All targets must succeed on an Agility Reaction Roll or take 4d6+9 physical damage. If a target marks an Armor Slot to reduce the damage, they must also mark a Stress.
- **Momentum - Reaction:** When the Kraken makes a successful attack against a PC, you gain a Fear.
