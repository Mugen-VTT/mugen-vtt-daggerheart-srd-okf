---
type: Adversary
title: "Rotted Zombie"
description: "A decaying corpse ambling toward their prey."
tags: [adversary, tier-1, minion]
status: stable
generated: { by: antigravity/gemini, at: "2026-12-26T15:35:00Z" }
sources:
  - id: dh-srd-2.0
    resource: "Daggerheart System Reference Document 2.0 (2026-08-25), p. 113"
    title: Daggerheart System Reference Document 2.0
    author: "team:darrington-press"
    last_modified: "2026-08-25T00:00:00Z"
x-dh-tier: 1
x-dh-adversary-type: "Minion"
x-dh-difficulty: 8
x-dh-thresholds: "None"
x-dh-hp: 1
x-dh-stress: 1
x-dh-attack-modifier: "−3"
x-dh-standard-attack: { name: "Bite", range: "Melee", damage: "2 phy" }
x-dh-features:
  - { name: "Minion (3)", type: "Passive" }
  - { name: "Group Attack", type: "Action" }
---

# Rotted Zombie

**Tier 1 Minion**

A decaying corpse ambling toward their prey.

**Motives & Tactics:** Eat flesh, hunger, maul, surround

| Difficulty | Thresholds | HP | Stress |
| :--- | :--- | :--- | :--- |
| 8 | None | 1 | 1 |

- **ATK:** −3
- **Bite:** Melee | 2 phy

## Features

- **Minion (3) - Passive:** The Zombie is defeated when they take any damage. For every 3 damage a PC deals to the Zombie, defeat an additional Minion within range the attack would succeed against.
- **Group Attack - Action:** Spend a Fear to choose a target and spotlight all Rotted Zombies within Close range of them. Those Minions move into Melee range of the target and make one shared attack roll. On a success, they deal 2 physical damage each. Combine this damage.
