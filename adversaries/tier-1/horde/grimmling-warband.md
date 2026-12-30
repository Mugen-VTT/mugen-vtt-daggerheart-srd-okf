---
type: Adversary
title: "Grimmling Warband"
description: "A cluster of small, strange creatures wearing armor fashioned from trash and stolen housewares."
tags: [adversary, tier-1, horde]
status: stable
generated: { by: antigravity/gemini, at: "2026-12-26T15:35:00Z" }
sources:
  - id: dh-srd-2.0
    resource: "Daggerheart System Reference Document 2.0 (2026-08-25), p. 101"
    title: Daggerheart System Reference Document 2.0
    author: "team:darrington-press"
    last_modified: "2026-08-25T00:00:00Z"
x-dh-tier: 1
x-dh-adversary-type: "Horde (4/HP)"
x-dh-difficulty: 12
x-dh-thresholds: { major: 5, severe: 11 }
x-dh-hp: 3
x-dh-stress: 2
x-dh-attack-modifier: "+1"
x-dh-standard-attack: { name: "Tailor’s Shears", range: "Melee", damage: "1d8+2 phy" }
x-dh-experiences: ["Traps +3"]
x-dh-features:
  - { name: "Horde (1d4+1)", type: "Passive" }
  - { name: "Cowardly", type: "Reaction" }
---

# Grimmling Warband

**Tier 1 Horde (4/HP)**

A cluster of small, strange creatures wearing armor fashioned from trash and stolen housewares.

**Motives & Tactics:** Ambush, celebrate a little too early, hit and run, infight, sabotage, sow chaos

| Difficulty | Thresholds | HP | Stress |
| :--- | :--- | :--- | :--- |
| 12 | 5/11 | 3 | 2 |

- **ATK:** +1
- **Tailor’s Shears:** Melee | 1d8+2 phy
- **Experience:** Traps +3

## Features

- **Horde (1d4+1) - Passive:** When the Warband has marked half or more of its HP, its standard attack deals 1d4+1 physical damage instead.
- **Cowardly - Reaction:** When the Warband marks its last Stress or an allied Leader is defeated, roll a d6. On a result of 2 or lower, the Warband flees the scene.
