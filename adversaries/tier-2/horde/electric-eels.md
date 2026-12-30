---
type: Adversary
title: "Electric Eels"
description: "A swarm of eels that encircle and electrocute."
tags: [adversary, tier-2, horde]
status: stable
generated: { by: antigravity/gemini, at: "2026-12-26T15:35:00Z" }
sources:
  - id: dh-srd-2.0
    resource: "Daggerheart System Reference Document 2.0 (2026-08-25), p. 118"
    title: Daggerheart System Reference Document 2.0
    author: "team:darrington-press"
    last_modified: "2026-08-25T00:00:00Z"
x-dh-tier: 2
x-dh-adversary-type: "Horde (2/HP)"
x-dh-difficulty: 14
x-dh-thresholds: { major: 10, severe: 20 }
x-dh-hp: 5
x-dh-stress: 3
x-dh-attack-modifier: "+0"
x-dh-standard-attack: { name: "Shocking Bite", range: "Melee", damage: "2d6+4 phy" }
x-dh-features:
  - { name: "Horde (2d4+1)", type: "Passive" }
  - { name: "Paralyzing Shock", type: "Action" }
---

# Electric Eels

**Tier 2 Horde (2/HP)**

A swarm of eels that encircle and electrocute.

**Motives & Tactics:** Avoid larger predators, shock prey, tear apart

| Difficulty | Thresholds | HP | Stress |
| :--- | :--- | :--- | :--- |
| 14 | 10/20 | 5 | 3 |

- **ATK:** +0
- **Shocking Bite:** Melee | 2d6+4 phy

## Features

- **Horde (2d4+1) - Passive:** When the Eels have marked half or more of their HP, their standard attack deals 2d4+1 physical damage instead.
- **Paralyzing Shock - Action:** Mark a Stress to make a standard attack against all targets within Very Close range. You gain a Fear for each target that marks HP.
