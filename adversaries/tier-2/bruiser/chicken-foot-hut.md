---
type: Adversary
title: "Chicken-Foot Hut"
description: "A tall wooden shack that moves around on giant chicken legs."
tags: [adversary, tier-2, bruiser]
status: stable
generated: { by: antigravity/gemini, at: "2026-12-26T15:35:00Z" }
sources:
  - id: dh-srd-2.0
    resource: "Daggerheart System Reference Document 2.0 (2026-08-25), p. 116"
    title: Daggerheart System Reference Document 2.0
    author: "team:darrington-press"
    last_modified: "2026-08-25T00:00:00Z"
x-dh-tier: 2
x-dh-adversary-type: "Bruiser"
x-dh-difficulty: 16
x-dh-thresholds: { major: 14, severe: 27 }
x-dh-hp: 8
x-dh-stress: 2
x-dh-attack-modifier: "+2"
x-dh-standard-attack: { name: "Clawed Feet", range: "Very Close", damage: "2d10+3 phy" }
x-dh-experiences: ["Forests +2"]
x-dh-features:
  - { name: "Fast", type: "Passive" }
  - { name: "Double Strike", type: "Action" }
  - { name: "Pin", type: "Reaction" }
---

# Chicken-Foot Hut

**Tier 2 Bruiser**

A tall wooden shack that moves around on giant chicken legs.

**Motives & Tactics:** Claw, protect master, run and jump, trample

| Difficulty | Thresholds | HP | Stress |
| :--- | :--- | :--- | :--- |
| 16 | 14/27 | 8 | 2 |

- **ATK:** +2
- **Clawed Feet:** Very Close | 2d10+3 phy
- **Experience:** Forests +2

## Features

- **Fast - Passive:** The Hut can move up to Far range when spotlighted.
- **Double Strike - Action:** Mark a Stress to make two standard attacks. If both attacks succeed against the same target, combine the damage.
- **Pin - Reaction:** When the Hut makes a successful standard attack, you can mark a Stress to temporarily Restrain the target. The Hut drags the [Restrained](../../../core-mechanics/conditions.md#restrained) target when it moves.
