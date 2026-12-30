---
type: Adversary
title: "Deep Dweller"
description: "A huge psychic lamprey that has pitch-black eyes and toxic tentacles."
tags: [adversary, tier-3, leader]
status: stable
generated: { by: antigravity/gemini, at: "2026-12-26T15:35:00Z" }
sources:
  - id: dh-srd-2.0
    resource: "Daggerheart System Reference Document 2.0 (2026-08-25), p. 133"
    title: Daggerheart System Reference Document 2.0
    author: "team:darrington-press"
    last_modified: "2026-08-25T00:00:00Z"
x-dh-tier: 3
x-dh-adversary-type: "Leader"
x-dh-difficulty: 17
x-dh-thresholds: { major: 22, severe: 42 }
x-dh-hp: 6
x-dh-stress: 6
x-dh-attack-modifier: "+5"
x-dh-standard-attack: { name: "Teeth & Tentacles", range: "Close", damage: "3d10+4 phy" }
x-dh-experiences: ["Ancient Mysteries +2", "Dark Water +2"]
x-dh-features:
  - { name: "Psychic Blast", type: "Action" }
  - { name: "Brain Drain", type: "Action" }
  - { name: "Call of the Deep", type: "Action" }
  - { name: "Mucosal Contamination", type: "Action" }
---

# Deep Dweller

**Tier 3 Leader**

A huge psychic lamprey that has pitch-black eyes and toxic tentacles.

**Motives & Tactics:** Abuse power, seek worship, stalk sunken ruins

| Difficulty | Thresholds | HP | Stress |
| :--- | :--- | :--- | :--- |
| 17 | 22/42 | 6 | 6 |

- **ATK:** +5
- **Teeth & Tentacles:** Close | 3d10+4 phy
- **Experience:** Ancient Mysteries +2, Dark Water +2

## Features

- **Psychic Blast - Action:** Spend a Fear to choose up to three targets within Close range and force them to make an Instinct or Knowledge Reaction Roll. Targets who succeed mark a Stress. Targets who fail take 3d10+4 direct magic damage and are [Vulnerable](../../../core-mechanics/conditions.md#vulnerable) until spotlighted.
- **Brain Drain - Action:** Mark a Stress to choose a [Vulnerable](../../../core-mechanics/conditions.md#vulnerable) PC within Very Close range. The target marks 1d4 Stress, and the Deep Dweller clears an equal number of HP.
- **Call of the Deep - Action:** Spend 2 Fear to summon 1d4 Cursed Merfolk, who appear at Far range and immediately take the spotlight.
- **Mucosal Contamination - Action:** Make an attack roll against a PC within Very Close range. On a success, the Deep Dweller uses its tentacles to immobilize the target, sliming them with toxic sludge. The target is [Restrained](../../../core-mechanics/conditions.md#restrained) until they break free or slip out with a successful Strength or Finesse Roll. Each time the Deep Dweller is spotlighted, all PCs [Restrained](../../../core-mechanics/conditions.md#restrained) in this way take 3d8 direct physical damage. The Deep Dweller releases all creatures [Restrained](../../../core-mechanics/conditions.md#restrained) by it when it’s defeated or takes Severe damage.
