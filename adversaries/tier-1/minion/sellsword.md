---
type: Adversary
title: "Sellsword"
description: "An armed mercenary testing their luck."
tags: [adversary, tier-1, minion]
status: stable
generated: { by: antigravity/gemini, at: "2026-12-26T15:35:00Z" }
sources:
  - id: dh-srd-2.0
    resource: "Daggerheart System Reference Document 2.0 (2026-08-25), p. 109"
    title: Daggerheart System Reference Document 2.0
    author: "team:darrington-press"
    last_modified: "2026-08-25T00:00:00Z"
x-dh-tier: 1
x-dh-adversary-type: "Minion"
x-dh-difficulty: 10
x-dh-thresholds: "None"
x-dh-hp: 1
x-dh-stress: 1
x-dh-attack-modifier: "+3"
x-dh-standard-attack: { name: "Longsword", range: "Melee", damage: "3 phy" }
x-dh-features:
  - { name: "Minion (4)", type: "Passive" }
  - { name: "Group Attack", type: "Action" }
---

# Sellsword

**Tier 1 Minion**

An armed mercenary testing their luck.

**Motives & Tactics:** Charge, lacerate, overwhelm, profit

| Difficulty | Thresholds | HP | Stress |
| :--- | :--- | :--- | :--- |
| 10 | None | 1 | 1 |

- **ATK:** +3
- **Longsword:** Melee | 3 phy

## Features

- **Minion (4) - Passive:** The Sellsword is defeated when they take any damage. For every 4 damage a PC deals to the Sellsword, defeat an additional Minion within range the attack would succeed against.
- **Group Attack - Action:** Spend a Fear to choose a target and spotlight all Sellswords within Close range of them. Those Minions move into Melee range of the target and make one shared attack roll. On a success, they deal 3 physical damage each. Combine this damage.
