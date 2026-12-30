---
type: Adversary
title: "Chimera"
description: "A giant fire-breathing monster that has a lion’s head, a goat’s body, and a serpent’s tail."
tags: [adversary, tier-3, bruiser]
status: stable
generated: { by: antigravity/gemini, at: "2026-12-26T15:35:00Z" }
sources:
  - id: dh-srd-2.0
    resource: "Daggerheart System Reference Document 2.0 (2026-08-25), p. 132"
    title: Daggerheart System Reference Document 2.0
    author: "team:darrington-press"
    last_modified: "2026-08-25T00:00:00Z"
x-dh-tier: 3
x-dh-adversary-type: "Bruiser"
x-dh-difficulty: 17
x-dh-thresholds: { major: 22, severe: 40 }
x-dh-hp: 9
x-dh-stress: 5
x-dh-attack-modifier: "+5"
x-dh-standard-attack: { name: "Claws", range: "Melee", damage: "3d12 phy" }
x-dh-experiences: ["Predator +3"]
x-dh-features:
  - { name: "Rending Jaws", type: "Passive" }
  - { name: "Double Claw", type: "Action" }
  - { name: "Breath of Fire", type: "Action" }
  - { name: "Serpent Strike", type: "Reaction" }
---

# Chimera

**Tier 3 Bruiser**

A giant fire-breathing monster that has a lion’s head, a goat’s body, and a serpent’s tail.

**Motives & Tactics:** Play with food, prowl territory, slay cattle

| Difficulty | Thresholds | HP | Stress |
| :--- | :--- | :--- | :--- |
| 17 | 22/40 | 9 | 5 |

- **ATK:** +5
- **Claws:** Melee | 3d12 phy
- **Experience:** Predator +3

## Features

- **Rending Jaws - Passive:** When the Chimera makes a successful attack against a PC, the target must mark 2 Armor Slots to reduce the severity by one threshold.
- **Double Claw - Action:** Mark a Stress to make two standard attacks. If both attacks succeed against the same target, combine the damage.
- **Breath of Fire - Action:** Spend a Fear to target up to three PCs in front of the Chimera within Close range. Each target must make an Agility Reaction Roll (20). Targets who fail take 3d12 magic damage. Targets who succeed must choose to mark either an Armor Slot or a Stress.
- **Serpent Strike - Reaction:** When a PC within Close range targets the Chimera with an attack, you can mark a Stress to attack the PC first. On a success, deal 4d4+10 physical damage and Poison them until their next rest or they succeed on a Knowledge Roll (20). While Poisoned, the target must roll a d6 before they make an action roll. On a result of 3 or lower, they must mark a Stress.
