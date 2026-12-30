---
type: Adversary
title: "Poltergeist"
description: "A baleful, translucent spirit that possesses inanimate objects."
tags: [adversary, tier-1, ranged]
status: stable
generated: { by: antigravity/gemini, at: "2026-12-26T15:35:00Z" }
sources:
  - id: dh-srd-2.0
    resource: "Daggerheart System Reference Document 2.0 (2026-08-25), p. 107"
    title: Daggerheart System Reference Document 2.0
    author: "team:darrington-press"
    last_modified: "2026-08-25T00:00:00Z"
x-dh-tier: 1
x-dh-adversary-type: "Ranged"
x-dh-difficulty: 9
x-dh-thresholds: { major: 4, severe: "None" }
x-dh-hp: 2
x-dh-stress: 2
x-dh-attack-modifier: "−1"
x-dh-standard-attack: { name: "Thrown Object", range: "Far", damage: "1d6+3 phy" }
x-dh-experiences: ["Spooky +3"]
x-dh-features:
  - { name: "Specter", type: "Passive" }
  - { name: "Possessor", type: "Action" }
  - { name: "Ghost Storm", type: "Action" }
---

# Poltergeist

**Tier 1 Ranged**

A baleful, translucent spirit that possesses inanimate objects.

**Motives & Tactics:** Flicker candles, rattle chains, shake windows, throw people around the room

| Difficulty | Thresholds | HP | Stress |
| :--- | :--- | :--- | :--- |
| 9 | 4/None | 2 | 2 |

- **ATK:** −1
- **Thrown Object:** Far | 1d6+3 phy
- **Experience:** Spooky +3

## Features

- **Specter - Passive:** The Poltergeist has resistance to physical damage. Mark a Stress to move up to Close range through solid objects.
- **Possessor - Action:** Mark a Stress to have the Poltergeist inhabit a nonmagical object that is entirely within Close range, infusing the object with a ghostly glow. The next time the Poltergeist would take damage, the object is destroyed instead, and the Poltergeist is expelled from it.
- **Ghost Storm - Action:** Spend a Fear to have the Poltergeist pull all unequipped nonmagical objects within Very Close range into a violent vortex. Each target in that area must make an Agility Reaction Roll. Targets who fail take 1d12+2 physical damage. Targets who succeed take half damage.
