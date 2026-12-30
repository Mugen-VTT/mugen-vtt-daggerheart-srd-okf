---
type: Adversary
title: "Jagged Knife Lieutenant"
description: "A seasoned bandit in quality leathers with a strong voice and cunning eyes."
tags: [adversary, tier-1, leader]
status: stable
generated: { by: antigravity/gemini, at: "2026-12-26T15:35:00Z" }
sources:
  - id: dh-srd-2.0
    resource: "Daggerheart System Reference Document 2.0 (2026-08-25), p. 103"
    title: Daggerheart System Reference Document 2.0
    author: "team:darrington-press"
    last_modified: "2026-08-25T00:00:00Z"
x-dh-tier: 1
x-dh-adversary-type: "Leader"
x-dh-difficulty: 13
x-dh-thresholds: { major: 7, severe: 14 }
x-dh-hp: 6
x-dh-stress: 3
x-dh-attack-modifier: "+2"
x-dh-standard-attack: { name: "Javelin", range: "Close", damage: "1d8+3 phy" }
x-dh-experiences: ["Local Knowledge +2"]
x-dh-features:
  - { name: "Tactician", type: "Action" }
  - { name: "More Where That Came From", type: "Action" }
  - { name: "Coup de Grace", type: "Action" }
  - { name: "Momentum", type: "Reaction" }
---

# Jagged Knife Lieutenant

**Tier 1 Leader**

A seasoned bandit in quality leathers with a strong voice and cunning eyes.

**Motives & Tactics:** Bully, command, profit, reinforce

| Difficulty | Thresholds | HP | Stress |
| :--- | :--- | :--- | :--- |
| 13 | 7/14 | 6 | 3 |

- **ATK:** +2
- **Javelin:** Close | 1d8+3 phy
- **Experience:** Local Knowledge +2

## Features

- **Tactician - Action:** When you spotlight the Lieutenant, mark a Stress to also spotlight two allies within Close range.
- **More Where That Came From - Action:** Summon three Jagged Knife Lackeys, who appear at Far range.
- **Coup de Grace - Action:** Spend a Fear to make an attack against a [Vulnerable](../../../core-mechanics/conditions.md#vulnerable) target within Close range. On a success, deal 2d6+12 physical damage and the target must mark a Stress.
- **Momentum - Reaction:** When the Lieutenant makes a successful attack against a PC, you gain a Fear.
