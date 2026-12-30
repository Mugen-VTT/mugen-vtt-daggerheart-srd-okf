---
type: Adversary
title: "Skeleton Archer"
description: "A fragile skeleton with a shortbow and arrows."
tags: [adversary, tier-1, ranged]
status: stable
generated: { by: antigravity/gemini, at: "2026-12-26T15:35:00Z" }
sources:
  - id: dh-srd-2.0
    resource: "Daggerheart System Reference Document 2.0 (2026-08-25), p. 109"
    title: Daggerheart System Reference Document 2.0
    author: "team:darrington-press"
    last_modified: "2026-08-25T00:00:00Z"
x-dh-tier: 1
x-dh-adversary-type: "Ranged"
x-dh-difficulty: 9
x-dh-thresholds: { major: 4, severe: 7 }
x-dh-hp: 3
x-dh-stress: 2
x-dh-attack-modifier: "+2"
x-dh-standard-attack: { name: "Shortbow", range: "Far", damage: "1d8+1 phy" }
x-dh-features:
  - { name: "Opportunist", type: "Passive" }
  - { name: "Deadly Shot", type: "Action" }
---

# Skeleton Archer

**Tier 1 Ranged**

A fragile skeleton with a shortbow and arrows.

**Motives & Tactics:** Perforate distracted targets, play dead, steal skin

| Difficulty | Thresholds | HP | Stress |
| :--- | :--- | :--- | :--- |
| 9 | 4/7 | 3 | 2 |

- **ATK:** +2
- **Shortbow:** Far | 1d8+1 phy

## Features

- **Opportunist - Passive:** When two or more adversaries are within Very Close range of a creature, all damage the Archer deals to that creature is doubled.
- **Deadly Shot - Action:** Make an attack against a [Vulnerable](../../../core-mechanics/conditions.md#vulnerable) target within Far range. On a success, mark a Stress to deal 3d4+8 physical damage.
