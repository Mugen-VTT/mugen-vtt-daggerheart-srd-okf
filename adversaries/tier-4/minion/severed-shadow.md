---
type: Adversary
title: "Severed Shadow"
description: "A two-dimensional living shadow bound to flat planes and surfaces."
tags: [adversary, tier-4, minion]
status: stable
generated: { by: antigravity/gemini, at: "2026-12-26T15:35:00Z" }
sources:
  - id: dh-srd-2.0
    resource: "Daggerheart System Reference Document 2.0 (2026-08-25), p. 154"
    title: Daggerheart System Reference Document 2.0
    author: "team:darrington-press"
    last_modified: "2026-08-25T00:00:00Z"
x-dh-tier: 4
x-dh-adversary-type: "Minion"
x-dh-difficulty: 19
x-dh-thresholds: "None"
x-dh-hp: 1
x-dh-stress: 2
x-dh-attack-modifier: "+3"
x-dh-standard-attack: { name: "Strangle", range: "Close", damage: "10 mag" }
x-dh-features:
  - { name: "Minion (12)", type: "Passive" }
  - { name: "Shadow Grapple", type: "Action" }
  - { name: "Group Attack", type: "Action" }
---

# Severed Shadow

**Tier 4 Minion**

A two-dimensional living shadow bound to flat planes and surfaces.

**Motives & Tactics:** Curse the light, slip between the cracks, split and reform

| Difficulty | Thresholds | HP | Stress |
| :--- | :--- | :--- | :--- |
| 19 | None | 1 | 2 |

- **ATK:** +3
- **Strangle:** Close | 10 mag

## Features

- **Minion (12) - Passive:** The Shadow is defeated when it takes any damage. For every 12 damage a PC deals to the Shadow, the PC defeats an additional Minion within range that the attack would succeed against.
- **Shadow Grapple - Action:** Mark a Stress to make an attack against a target within Close range. On a success, the target becomes [Vulnerable](../../../core-mechanics/conditions.md#vulnerable) and must mark a Stress when they take an action until the Shadow is defeated.
- **Group Attack - Action:** Spend a Fear to choose a target and spotlight all Severed Shadows within Close range of them. Those Minions move into Melee range of the target and make one shared attack roll. On a success, they deal 10 magic damage each. Combine this damage.
