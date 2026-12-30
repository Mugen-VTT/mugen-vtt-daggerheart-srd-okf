---
type: Adversary
title: "Pirate Captain"
description: "A charismatic sea dog with an impressive hat, eager to raid and plunder."
tags: [adversary, tier-1, leader]
status: stable
generated: { by: antigravity/gemini, at: "2026-12-26T15:35:00Z" }
sources:
  - id: dh-srd-2.0
    resource: "Daggerheart System Reference Document 2.0 (2026-08-25), p. 107"
    title: Daggerheart System Reference Document 2.0
    author: "team:darrington-press"
    last_modified: "2026-08-25T00:00:00Z"
x-dh-tier: 1
x-dh-adversary-type: "Leader"
x-dh-difficulty: 14
x-dh-thresholds: { major: 7, severe: 14 }
x-dh-hp: 7
x-dh-stress: 5
x-dh-attack-modifier: "+4"
x-dh-standard-attack: { name: "Cutlass", range: "Melee", damage: "1d12+2 phy" }
x-dh-experiences: ["Commander +2", "Sailor +3"]
x-dh-features:
  - { name: "Swashbuckler", type: "Passive" }
  - { name: "Reinforcements", type: "Action" }
  - { name: "No Quarter", type: "Action" }
  - { name: "Momentum", type: "Reaction" }
---

# Pirate Captain

**Tier 1 Leader**

A charismatic sea dog with an impressive hat, eager to raid and plunder.

**Motives & Tactics:** Command, make ’em walk the plank, plunder, raid

| Difficulty | Thresholds | HP | Stress |
| :--- | :--- | :--- | :--- |
| 14 | 7/14 | 7 | 5 |

- **ATK:** +4
- **Cutlass:** Melee | 1d12+2 phy
- **Experience:** Commander +2, Sailor +3

## Features

- **Swashbuckler - Passive:** When the Captain marks 2 or fewer HP from an attack within Melee range, the attacker must mark a Stress.
- **Reinforcements - Action:** Once per scene, mark a Stress to summon a Pirate Raiders Horde, which appears at Far range.
- **No Quarter - Action:** Spend a Fear to choose a target who has three or more Pirates within Melee range of them. The Captain leads the Pirates in hurling threats and promises of a watery grave. The target must make a Presence Reaction Roll. On a failure, the target marks 1d4+1 Stress. On a success, they must mark a Stress.
- **Momentum - Reaction:** When the Captain makes a successful attack against a PC, you gain a Fear.
