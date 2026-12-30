---
type: Adversary
title: "Entombed Skin Beetles"
description: "Flesh-eating beetles that burrow beneath the skin."
tags: [adversary, tier-2, horde]
status: stable
generated: { by: antigravity/gemini, at: "2026-12-26T15:35:00Z" }
sources:
  - id: dh-srd-2.0
    resource: "Daggerheart System Reference Document 2.0 (2026-08-25), p. 119"
    title: Daggerheart System Reference Document 2.0
    author: "team:darrington-press"
    last_modified: "2026-08-25T00:00:00Z"
x-dh-tier: 2
x-dh-adversary-type: "Horde (5/HP)"
x-dh-difficulty: 14
x-dh-thresholds: { major: 10, severe: 20 }
x-dh-hp: 5
x-dh-stress: 3
x-dh-attack-modifier: "+0"
x-dh-standard-attack: { name: "Pincers", range: "Melee", damage: "2d8+2 phy" }
x-dh-experiences: ["Tombs +3"]
x-dh-features:
  - { name: "Horde (2d4+1)", type: "Passive" }
  - { name: "Momentum", type: "Passive" }
  - { name: "Omophagous", type: "Action" }
---

# Entombed Skin Beetles

**Tier 2 Horde (5/HP)**

Flesh-eating beetles that burrow beneath the skin.

**Motives & Tactics:** Carpet the ground, consume the living, crawl under clothing

| Difficulty | Thresholds | HP | Stress |
| :--- | :--- | :--- | :--- |
| 14 | 10/20 | 5 | 3 |

- **ATK:** +0
- **Pincers:** Melee | 2d8+2 phy
- **Experience:** Tombs +3

## Features

- **Horde (2d4+1) - Passive:** When the Beetles have marked half or more of their HP, their standard attack deals 2d4+1 physical damage instead.
- **Momentum - Passive:** When the Beetles make a successful attack against a PC, you gain a Fear.
- **Omophagous - Action:** Mark a HP to have 5 Beetles burrow under the skin of a PC within Melee range, forcing them to mark a Stress and Infecting them. While Infected, the target takes 6 direct physical damage every time they roll with Fear. This condition is cleared when the PC clears a HP or a Stress.
