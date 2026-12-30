---
type: Adversary
title: "Cult Fang"
description: "A professional killer-turned-cultist."
tags: [adversary, tier-2, skulk]
status: stable
generated: { by: antigravity/gemini, at: "2026-12-26T15:35:00Z" }
sources:
  - id: dh-srd-2.0
    resource: "Daggerheart System Reference Document 2.0 (2026-08-25), p. 116"
    title: Daggerheart System Reference Document 2.0
    author: "team:darrington-press"
    last_modified: "2026-08-25T00:00:00Z"
x-dh-tier: 2
x-dh-adversary-type: "Skulk"
x-dh-difficulty: 15
x-dh-thresholds: { major: 9, severe: 17 }
x-dh-hp: 4
x-dh-stress: 4
x-dh-attack-modifier: "+2"
x-dh-standard-attack: { name: "Long Knife", range: "Melee", damage: "2d8+4 phy" }
x-dh-features:
  - { name: "Shadow’s Embrace", type: "Passive" }
  - { name: "Pick Off the Straggler", type: "Action" }
---

# Cult Fang

**Tier 2 Skulk**

A professional killer-turned-cultist.

**Motives & Tactics:** Capture sacrifices, isolate prey, rise in the ranks

| Difficulty | Thresholds | HP | Stress |
| :--- | :--- | :--- | :--- |
| 15 | 9/17 | 4 | 4 |

- **ATK:** +2
- **Long Knife:** Melee | 2d8+4 phy

## Features

- **Shadow’s Embrace - Passive:** The Fang can climb and walk on vertical surfaces. Mark a Stress to move from one shadow to another within Far range.
- **Pick Off the Straggler - Action:** Mark a Stress to cause a target within Melee range to make an Instinct Reaction Roll. On a failure, the target must mark 2 Stress and is teleported with the Fang to a shadow within Far range, making them temporarily [Vulnerable](../../../core-mechanics/conditions.md#vulnerable). On a success, the target must mark a Stress.
