---
type: Adversary
title: "Minor Chaos Elemental"
description: "A coruscating mass of uncontrollable magic."
tags: [adversary, tier-1, solo]
status: stable
generated: { by: antigravity/gemini, at: "2026-12-26T15:35:00Z" }
sources:
  - id: dh-srd-2.0
    resource: "Daggerheart System Reference Document 2.0 (2026-08-25), p. 104"
    title: Daggerheart System Reference Document 2.0
    author: "team:darrington-press"
    last_modified: "2026-08-25T00:00:00Z"
x-dh-tier: 1
x-dh-adversary-type: "Solo"
x-dh-difficulty: 14
x-dh-thresholds: { major: 7, severe: 14 }
x-dh-hp: 7
x-dh-stress: 3
x-dh-attack-modifier: "+3"
x-dh-standard-attack: { name: "Warp Blast", range: "Close", damage: "1d12+6 mag" }
x-dh-features:
  - { name: "Arcane Form", type: "Passive" }
  - { name: "Sickening Flux", type: "Action" }
  - { name: "Remake Reality", type: "Action" }
  - { name: "Magical Reflection", type: "Reaction" }
  - { name: "Momentum", type: "Reaction" }
---

# Minor Chaos Elemental

**Tier 1 Solo**

A coruscating mass of uncontrollable magic.

**Motives & Tactics:** Confound, destabilize, transmogrify

| Difficulty | Thresholds | HP | Stress |
| :--- | :--- | :--- | :--- |
| 14 | 7/14 | 7 | 3 |

- **ATK:** +3
- **Warp Blast:** Close | 1d12+6 mag

## Features

- **Arcane Form - Passive:** The Elemental is resistant to magic damage.
- **Sickening Flux - Action:** Mark a HP to force all targets within Close range to mark a Stress and become [Vulnerable](../../../core-mechanics/conditions.md#vulnerable) until their next rest or they clear a HP.
- **Remake Reality - Action:** Spend a Fear to transform the area within Very Close range into a different biome. All targets within this area take 2d6+3 direct magic damage.
- **Magical Reflection - Reaction:** When the Elemental takes damage from an attack within Close range, deal an amount of damage to the attacker equal to half the damage they dealt.
- **Momentum - Reaction:** When the Elemental makes a successful attack against a PC, you gain a Fear.
