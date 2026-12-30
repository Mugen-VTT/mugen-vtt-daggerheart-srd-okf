---
type: Adversary
title: "Storm Titan"
description: "An ancient, wise, and temperamental goliath who has hair made of mist and electricity crackling across their skin."
tags: [adversary, tier-3, solo]
status: stable
generated: { by: antigravity/gemini, at: "2026-12-26T15:35:00Z" }
sources:
  - id: dh-srd-2.0
    resource: "Daggerheart System Reference Document 2.0 (2026-08-25), p. 140"
    title: Daggerheart System Reference Document 2.0
    author: "team:darrington-press"
    last_modified: "2026-08-25T00:00:00Z"
x-dh-tier: 3
x-dh-adversary-type: "Solo"
x-dh-difficulty: 20
x-dh-thresholds: { major: 35, severe: 70 }
x-dh-hp: 11
x-dh-stress: 8
x-dh-attack-modifier: "+7"
x-dh-standard-attack: { name: "Lightning Bolt", range: "Far", damage: "3d20+10 mag" }
x-dh-experiences: ["Power of the Storm +3"]
x-dh-features:
  - { name: "Relentless (3)", type: "Passive" }
  - { name: "Momentum", type: "Passive" }
  - { name: "Ball Lightning", type: "Action" }
  - { name: "Storm Bringer", type: "Action" }
  - { name: "Thunderclap", type: "Action" }
---

# Storm Titan

**Tier 3 Solo**

An ancient, wise, and temperamental goliath who has hair made of mist and electricity crackling across their skin.

**Motives & Tactics:** Erupt violently, wait, watch

| Difficulty | Thresholds | HP | Stress |
| :--- | :--- | :--- | :--- |
| 20 | 35/70 | 11 | 8 |

- **ATK:** +7
- **Lightning Bolt:** Far | 3d20+10 mag
- **Experience:** Power of the Storm +3

## Features

- **Relentless (3) - Passive:** The Titan can be spotlighted up to three times per GM turn. Spend Fear as usual to spotlight them.
- **Momentum - Passive:** When the Titan makes a successful attack against a PC, you gain a Fear.
- **Ball Lightning - Action:** Spend a Fear to have the Titan conjure 1d4 spheres of electrical energy within Close range. When the Titan is spotlighted, they can move each sphere up to Close range. When a sphere moves within Very Close range of a PC, the PC takes 4d6 magic damage, and the sphere disappears. Each sphere has the same Difficulty as the Titan and disappears if a creature deals magic damage to it.
- **Storm Bringer - Action:** Mark a Stress to have the Titan conjure a raging storm. Each PC within Close range of the Titan must make a Strength Reaction Roll. Targets who fail take 3d12 magic damage and are [Vulnerable](../../../core-mechanics/conditions.md#vulnerable) until they are spotlighted. Targets who succeed take half damage.
- **Thunderclap - Action:** Spend a Fear to target up to three PCs in front of the Titan within Close range. Each target marks a Stress and becomes [Vulnerable](../../../core-mechanics/conditions.md#vulnerable) until they roll with Hope.
