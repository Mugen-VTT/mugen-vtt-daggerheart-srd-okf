---
type: Adversary
title: "Elk"
description: "A large deer."
tags: [adversary, tier-1, skulk]
status: stable
generated: { by: antigravity/gemini, at: "2026-12-26T15:35:00Z" }
sources:
  - id: dh-srd-2.0
    resource: "Daggerheart System Reference Document 2.0 (2026-08-25), p. 100"
    title: Daggerheart System Reference Document 2.0
    author: "team:darrington-press"
    last_modified: "2026-08-25T00:00:00Z"
x-dh-tier: 1
x-dh-adversary-type: "Skulk"
x-dh-difficulty: 13
x-dh-thresholds: { major: 4, severe: 8 }
x-dh-hp: 3
x-dh-stress: 2
x-dh-attack-modifier: "+0"
x-dh-standard-attack: { name: "Antlers", range: "Melee", damage: "1d8+1 phy" }
x-dh-experiences: ["Keen Senses +3", "Run +3"]
x-dh-features:
  - { name: "Headbutt", type: "Passive" }
  - { name: "Bolt", type: "Reaction" }
---

# Elk

**Tier 1 Skulk**

A large deer.

**Motives & Tactics:** Bound away, graze, rut, sense danger

| Difficulty | Thresholds | HP | Stress |
| :--- | :--- | :--- | :--- |
| 13 | 4/8 | 3 | 2 |

- **ATK:** +0
- **Antlers:** Melee | 1d8+1 phy
- **Experience:** Keen Senses +3, Run +3

## Features

- **Headbutt - Passive:** When the Elk moves from Close range or farther before making a standard attack, it deals 1d12+2 physical damage instead of its standard damage.
- **Bolt - Reaction:** When the Elk marks a HP or Stress, it must succeed on a Reaction Roll (10) or flee the scene.
