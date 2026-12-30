---
type: Adversary
title: "Viper"
description: "A small serpent that envenomates its prey with hinged fangs."
tags: [adversary, tier-1, minion]
status: stable
generated: { by: antigravity/gemini, at: "2026-12-26T15:35:00Z" }
sources:
  - id: dh-srd-2.0
    resource: "Daggerheart System Reference Document 2.0 (2026-08-25), p. 111"
    title: Daggerheart System Reference Document 2.0
    author: "team:darrington-press"
    last_modified: "2026-08-25T00:00:00Z"
x-dh-tier: 1
x-dh-adversary-type: "Minion"
x-dh-difficulty: 11
x-dh-thresholds: "None"
x-dh-hp: 1
x-dh-stress: 1
x-dh-attack-modifier: "+3"
x-dh-standard-attack: { name: "Bite", range: "Melee", damage: "1 phy" }
x-dh-experiences: ["Grounded +4"]
x-dh-features:
  - { name: "Minion (4)", type: "Passive" }
  - { name: "Venomous", type: "Passive" }
  - { name: "Group Attack", type: "Action" }
---

# Viper

**Tier 1 Minion**

A small serpent that envenomates its prey with hinged fangs.

**Motives & Tactics:** Lie in wait, slither, strike

| Difficulty | Thresholds | HP | Stress |
| :--- | :--- | :--- | :--- |
| 11 | None | 1 | 1 |

- **ATK:** +3
- **Bite:** Melee | 1 phy
- **Experience:** Grounded +4

## Features

- **Minion (4) - Passive:** The Viper is defeated when it takes any damage. For every 4 damage a PC deals to the Viper, the PC defeats an additional Minion within range the attack would succeed against.
- **Venomous - Passive:** When the Viper makes a successful standard attack, the target becomes temporarily Envenomated. While Envenomated, the target must mark a Stress whenever they make an action roll.
- **Group Attack - Action:** Spend a Fear to choose a target and spotlight all Vipers within Close range of them. Those Minions move into Melee range of the target and make one shared attack roll. On a success, they deal 1 physical damage each. Combine this damage.
