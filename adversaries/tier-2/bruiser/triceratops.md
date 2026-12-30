---
type: Adversary
title: "Triceratops"
description: "A large dinosaur that has an armored frill and three horns."
tags: [adversary, tier-2, bruiser]
status: stable
generated: { by: antigravity/gemini, at: "2026-12-26T15:35:00Z" }
sources:
  - id: dh-srd-2.0
    resource: "Daggerheart System Reference Document 2.0 (2026-08-25), p. 129"
    title: Daggerheart System Reference Document 2.0
    author: "team:darrington-press"
    last_modified: "2026-08-25T00:00:00Z"
x-dh-tier: 2
x-dh-adversary-type: "Bruiser"
x-dh-difficulty: 15
x-dh-thresholds: { major: 14, severe: 28 }
x-dh-hp: 7
x-dh-stress: 5
x-dh-attack-modifier: "+2"
x-dh-standard-attack: { name: "Horns", range: "Very Close", damage: "2d10+4 phy" }
x-dh-experiences: ["Defender +3"]
x-dh-features:
  - { name: "Leathery Hide", type: "Passive" }
  - { name: "Tail Swipe", type: "Action" }
  - { name: "Bull Rush", type: "Action" }
---

# Triceratops

**Tier 2 Bruiser**

A large dinosaur that has an armored frill and three horns.

**Motives & Tactics:** Eat ferns, move in herds for protection, patrol the watering hole

| Difficulty | Thresholds | HP | Stress |
| :--- | :--- | :--- | :--- |
| 15 | 14/28 | 7 | 5 |

- **ATK:** +2
- **Horns:** Very Close | 2d10+4 phy
- **Experience:** Defender +3

## Features

- **Leathery Hide - Passive:** When the Triceratops would be forced to mark HP, you can mark any number of Stress instead of an equal number of HP.
- **Tail Swipe - Action:** Mark a Stress to choose up to three targets within Very Close range. Each target must make an Agility Reaction Roll. Targets who fail take 5d6 physical damage. Targets who succeed take half damage.
- **Bull Rush - Action:** Mark a Stress to choose a target within Close range. The Triceratops moves into Melee range with the target and makes an attack. On a success, deal 3d10 direct physical damage.
