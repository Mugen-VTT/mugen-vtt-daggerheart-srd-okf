---
type: Adversary
title: "Zombie Pack"
description: "A group of shambling corpses instinctively moving together."
tags: [adversary, tier-1, horde]
status: stable
generated: { by: antigravity/gemini, at: "2026-12-26T15:35:00Z" }
sources:
  - id: dh-srd-2.0
    resource: "Daggerheart System Reference Document 2.0 (2026-08-25), p. 113"
    title: Daggerheart System Reference Document 2.0
    author: "team:darrington-press"
    last_modified: "2026-08-25T00:00:00Z"
x-dh-tier: 1
x-dh-adversary-type: "Horde (2/HP)"
x-dh-difficulty: 8
x-dh-thresholds: { major: 6, severe: 12 }
x-dh-hp: 6
x-dh-stress: 3
x-dh-attack-modifier: "−1"
x-dh-standard-attack: { name: "Bite", range: "Melee", damage: "1d10+2 phy" }
x-dh-features:
  - { name: "Horde (1d4+2)", type: "Passive" }
  - { name: "Overwhelm", type: "Reaction" }
---

# Zombie Pack

**Tier 1 Horde (2/HP)**

A group of shambling corpses instinctively moving together.

**Motives & Tactics:** Consume flesh, hunger, maul

| Difficulty | Thresholds | HP | Stress |
| :--- | :--- | :--- | :--- |
| 8 | 6/12 | 6 | 3 |

- **ATK:** −1
- **Bite:** Melee | 1d10+2 phy

## Features

- **Horde (1d4+2) - Passive:** When the Zombies have marked half or more of their HP, their standard attack deals 1d4+2 physical damage instead.
- **Overwhelm - Reaction:** When the Zombies mark HP from an attack within Melee range, you can mark a Stress to make a standard attack against the attacker.
