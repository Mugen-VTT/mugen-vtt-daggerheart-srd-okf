---
type: Adversary
title: "Pirate Raiders"
description: "Seafaring scoundrels moving in a ravaging pack."
tags: [adversary, tier-1, horde]
status: stable
generated: { by: antigravity/gemini, at: "2026-12-26T15:35:00Z" }
sources:
  - id: dh-srd-2.0
    resource: "Daggerheart System Reference Document 2.0 (2026-08-25), p. 107"
    title: Daggerheart System Reference Document 2.0
    author: "team:darrington-press"
    last_modified: "2026-08-25T00:00:00Z"
x-dh-tier: 1
x-dh-adversary-type: "Horde (3/HP)"
x-dh-difficulty: 12
x-dh-thresholds: { major: 5, severe: 11 }
x-dh-hp: 4
x-dh-stress: 3
x-dh-attack-modifier: "+1"
x-dh-standard-attack: { name: "Cutlass", range: "Melee", damage: "1d8+2 phy" }
x-dh-experiences: ["Sailor +3"]
x-dh-features:
  - { name: "Horde (1d4+1)", type: "Passive" }
  - { name: "Swashbuckler", type: "Passive" }
---

# Pirate Raiders

**Tier 1 Horde (3/HP)**

Seafaring scoundrels moving in a ravaging pack.

**Motives & Tactics:** Gang up, plunder, raid

| Difficulty | Thresholds | HP | Stress |
| :--- | :--- | :--- | :--- |
| 12 | 5/11 | 4 | 3 |

- **ATK:** +1
- **Cutlass:** Melee | 1d8+2 phy
- **Experience:** Sailor +3

## Features

- **Horde (1d4+1) - Passive:** When the Raiders have marked half or more of their HP, their standard attack deals 1d4+1 physical damage instead.
- **Swashbuckler - Passive:** When the Raiders mark 2 or fewer HP from an attack within Melee range, the attacker must mark a Stress.
