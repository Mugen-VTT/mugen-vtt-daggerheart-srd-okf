---
type: Adversary
title: "Scarecrow"
description: "A bundle of straw bound into a humanoid shape, clothed in rags, and animated by a trapped soul."
tags: [adversary, tier-2, standard]
status: stable
generated: { by: antigravity/gemini, at: "2026-12-26T15:35:00Z" }
sources:
  - id: dh-srd-2.0
    resource: "Daggerheart System Reference Document 2.0 (2026-08-25), p. 127"
    title: Daggerheart System Reference Document 2.0
    author: "team:darrington-press"
    last_modified: "2026-08-25T00:00:00Z"
x-dh-tier: 2
x-dh-adversary-type: "Standard"
x-dh-difficulty: 15
x-dh-thresholds: { major: 7, severe: 15 }
x-dh-hp: 4
x-dh-stress: 3
x-dh-attack-modifier: "+1"
x-dh-standard-attack: { name: "Sickle", range: "Melee", damage: "2d6+1 phy" }
x-dh-experiences: ["Birds +2", "Fields +2"]
x-dh-features:
  - { name: "Made of Straw", type: "Passive" }
  - { name: "Terror Vision", type: "Action" }
---

# Scarecrow

**Tier 2 Standard**

A bundle of straw bound into a humanoid shape, clothed in rags, and animated by a trapped soul.

**Motives & Tactics:** Pull yourself together, scratch and claw

| Difficulty | Thresholds | HP | Stress |
| :--- | :--- | :--- | :--- |
| 15 | 7/15 | 4 | 3 |

- **ATK:** +1
- **Sickle:** Melee | 2d6+1 phy
- **Experience:** Birds +2, Fields +2

## Features

- **Made of Straw - Passive:** The Scarecrow has resistance to physical damage but takes double damage from fire.
- **Terror Vision - Action:** Spend a Fear to have the Scarecrow lock eyes with a PC within Very Close range, dealing 2d8 magic damage and making them [Vulnerable](../../../core-mechanics/conditions.md#vulnerable) until they roll with Hope.
