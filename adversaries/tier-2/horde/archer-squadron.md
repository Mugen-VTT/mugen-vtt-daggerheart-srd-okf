---
type: Adversary
title: "Archer Squadron"
description: "A group of trained archers bearing massive bows."
tags: [adversary, tier-2, horde]
status: stable
generated: { by: antigravity/gemini, at: "2026-12-26T15:35:00Z" }
sources:
  - id: dh-srd-2.0
    resource: "Daggerheart System Reference Document 2.0 (2026-08-25), p. 114"
    title: Daggerheart System Reference Document 2.0
    author: "team:darrington-press"
    last_modified: "2026-08-25T00:00:00Z"
x-dh-tier: 2
x-dh-adversary-type: "Horde (2/HP)"
x-dh-difficulty: 13
x-dh-thresholds: { major: 8, severe: 16 }
x-dh-hp: 4
x-dh-stress: 3
x-dh-attack-modifier: "+0"
x-dh-standard-attack: { name: "Longbow", range: "Far", damage: "2d6+3 phy" }
x-dh-features:
  - { name: "Horde (1d6+3)", type: "Passive" }
  - { name: "Focused Volley", type: "Action" }
  - { name: "Suppressing Fire", type: "Action" }
---

# Archer Squadron

**Tier 2 Horde (2/HP)**

A group of trained archers bearing massive bows.

**Motives & Tactics:** Stick together, survive, volley fire

| Difficulty | Thresholds | HP | Stress |
| :--- | :--- | :--- | :--- |
| 13 | 8/16 | 4 | 3 |

- **ATK:** +0
- **Longbow:** Far | 2d6+3 phy

## Features

- **Horde (1d6+3) - Passive:** When the Squadron has marked half or more of their HP, their standard attack deals 1d6+3 physical damage instead.
- **Focused Volley - Action:** Spend a Fear to target a point within Far range. Make an attack with advantage against all targets within Close range of that point. Targets the Squadron succeeds against take 1d10+4 physical damage.
- **Suppressing Fire - Action:** Mark a Stress to target a point within Far range. Until the next roll with Fear, a creature who moves within Close range of that point must make an Agility Reaction Roll. On a failure, they take 2d6+3 physical damage. On a success, they take half damage.
