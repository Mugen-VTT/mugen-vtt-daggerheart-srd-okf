---
type: Adversary
title: "Cephilith Priest"
description: "A perpetually moist, faceless humanoid from the Outer Realms who has elongated fingers and translucent skin, under which one can see wriggling worms."
tags: [adversary, tier-4, leader]
status: stable
generated: { by: antigravity/gemini, at: "2026-12-26T15:35:00Z" }
sources:
  - id: dh-srd-2.0
    resource: "Daggerheart System Reference Document 2.0 (2026-08-25), p. 146"
    title: Daggerheart System Reference Document 2.0
    author: "team:darrington-press"
    last_modified: "2026-08-25T00:00:00Z"
x-dh-tier: 4
x-dh-adversary-type: "Leader"
x-dh-difficulty: 20
x-dh-thresholds: { major: 37, severe: 70 }
x-dh-hp: 7
x-dh-stress: 5
x-dh-attack-modifier: "+8"
x-dh-standard-attack: { name: "Psychic Strike", range: "Far", damage: "4d10+10 mag" }
x-dh-experiences: ["Outer Realms +4"]
x-dh-features:
  - { name: "Psychic Blast", type: "Action" }
  - { name: "Cerebral Incursion", type: "Action" }
  - { name: "Telekinetic Grasp", type: "Reaction" }
---

# Cephilith Priest

**Tier 4 Leader**

A perpetually moist, faceless humanoid from the Outer Realms who has elongated fingers and translucent skin, under which one can see wriggling worms.

**Motives & Tactics:** Break the unbelievers’ minds, prepare this world for the Cephilith Titan’s arrival, sing its praises

| Difficulty | Thresholds | HP | Stress |
| :--- | :--- | :--- | :--- |
| 20 | 37/70 | 7 | 5 |

- **ATK:** +8
- **Psychic Strike:** Far | 4d10+10 mag
- **Experience:** Outer Realms +4

## Features

- **Psychic Blast - Action:** Spend a Fear to choose up to three PCs within Close range and force them to make a Knowledge Reaction Roll. Targets who succeed take 2d10+5 direct magic damage. Targets who fail take 4d10+10 direct magic damage and are [Vulnerable](../../../core-mechanics/conditions.md#vulnerable) until spotlighted.
- **Cerebral Incursion - Action:** Spend a Fear to choose a [Vulnerable](../../../core-mechanics/conditions.md#vulnerable) target within Melee range. The Priest grabs the target and inserts their elongated fingers into the target’s ears, nose, and mouth. The target must succeed on a Strength Reaction Roll or mark 1d6 Stress, and the Priest clears an equal number of Stress.
- **Telekinetic Grasp - Reaction:** When the Priest makes a successful standard attack against a PC, you can mark a Stress to Restrain the target until they spend a Hope.
