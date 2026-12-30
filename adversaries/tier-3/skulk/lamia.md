---
type: Adversary
title: "Lamia"
description: "A snake-tailed humanoid monster who stalks the night to absorb the life energy of sleeping people."
tags: [adversary, tier-3, skulk]
status: stable
generated: { by: antigravity/gemini, at: "2026-12-26T15:35:00Z" }
sources:
  - id: dh-srd-2.0
    resource: "Daggerheart System Reference Document 2.0 (2026-08-25), p. 137"
    title: Daggerheart System Reference Document 2.0
    author: "team:darrington-press"
    last_modified: "2026-08-25T00:00:00Z"
x-dh-tier: 3
x-dh-adversary-type: "Skulk"
x-dh-difficulty: 17
x-dh-thresholds: { major: 18, severe: 35 }
x-dh-hp: 6
x-dh-stress: 5
x-dh-attack-modifier: "+3"
x-dh-standard-attack: { name: "Curved Dagger", range: "Melee", damage: "3d8+4 phy" }
x-dh-experiences: ["Snaky +3"]
x-dh-features:
  - { name: "Constriction", type: "Action" }
  - { name: "Life Leech", type: "Action" }
  - { name: "Sleep Toxin", type: "Reaction" }
---

# Lamia

**Tier 3 Skulk**

A snake-tailed humanoid monster who stalks the night to absorb the life energy of sleeping people.

**Motives & Tactics:** Attack the unaware, avoid sunlight, leech life force, put to sleep, slither through tall grass

| Difficulty | Thresholds | HP | Stress |
| :--- | :--- | :--- | :--- |
| 17 | 18/35 | 6 | 5 |

- **ATK:** +3
- **Curved Dagger:** Melee | 3d8+4 phy
- **Experience:** Snaky +3

## Features

- **Constriction - Action:** Mark a Stress to have the Lamia wrap their tail around a PC within Melee range and squeeze. The target must succeed on a Finesse Reaction Roll or become Constricted until the Lamia moves or takes Major or greater damage. While Constricted, the target is [Restrained](../../../core-mechanics/conditions.md#restrained) and must mark a Stress when the Lamia takes the spotlight.
- **Life Leech - Action:** Mark a Stress to force a [Vulnerable](../../../core-mechanics/conditions.md#vulnerable) or [Restrained](../../../core-mechanics/conditions.md#restrained) target within Melee range to mark 1d4−1 HP. The Lamia then clears an equal number of HP.
- **Sleep Toxin - Reaction:** When the Lamia makes a successful standard attack against a PC, you can spend a Fear to make them [Vulnerable](../../../core-mechanics/conditions.md#vulnerable) until they succeed on a Instinct Roll (19).
