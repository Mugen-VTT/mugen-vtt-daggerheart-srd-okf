---
type: Adversary
title: "Jagged Knife Shadow"
description: "A nimble scoundrel bearing a wicked knife and utilizing shadow magic to isolate targets."
tags: [adversary, tier-1, skulk]
status: stable
generated: { by: antigravity/gemini, at: "2026-12-26T15:35:00Z" }
sources:
  - id: dh-srd-2.0
    resource: "Daggerheart System Reference Document 2.0 (2026-08-25), p. 103"
    title: Daggerheart System Reference Document 2.0
    author: "team:darrington-press"
    last_modified: "2026-08-25T00:00:00Z"
x-dh-tier: 1
x-dh-adversary-type: "Skulk"
x-dh-difficulty: 12
x-dh-thresholds: { major: 4, severe: 8 }
x-dh-hp: 3
x-dh-stress: 3
x-dh-attack-modifier: "+1"
x-dh-standard-attack: { name: "Daggers", range: "Melee", damage: "1d4+4 phy" }
x-dh-experiences: ["Intrusion +3"]
x-dh-features:
  - { name: "Backstab", type: "Passive" }
  - { name: "Cloaked", type: "Action" }
---

# Jagged Knife Shadow

**Tier 1 Skulk**

A nimble scoundrel bearing a wicked knife and utilizing shadow magic to isolate targets.

**Motives & Tactics:** Ambush, conceal, divide, profit

| Difficulty | Thresholds | HP | Stress |
| :--- | :--- | :--- | :--- |
| 12 | 4/8 | 3 | 3 |

- **ATK:** +1
- **Daggers:** Melee | 1d4+4 phy
- **Experience:** Intrusion +3

## Features

- **Backstab - Passive:** When the Shadow succeeds on a standard attack that has advantage, they deal 1d6+6 physical damage instead of their standard damage.
- **Cloaked - Action:** Become [Hidden](../../../core-mechanics/conditions.md#hidden) until after the Shadow’s next attack. Attacks made while [Hidden](../../../core-mechanics/conditions.md#hidden) from this feature have advantage.
