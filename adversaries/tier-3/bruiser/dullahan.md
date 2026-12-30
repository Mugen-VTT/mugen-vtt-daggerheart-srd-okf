---
type: Adversary
title: "Dullahan"
description: "A horse-mounted specter holding their own severed head in one hand and wielding a whip fashioned from a human spine in the other."
tags: [adversary, tier-3, bruiser]
status: stable
generated: { by: antigravity/gemini, at: "2026-12-26T15:35:00Z" }
sources:
  - id: dh-srd-2.0
    resource: "Daggerheart System Reference Document 2.0 (2026-08-25), p. 135"
    title: Daggerheart System Reference Document 2.0
    author: "team:darrington-press"
    last_modified: "2026-08-25T00:00:00Z"
x-dh-tier: 3
x-dh-adversary-type: "Bruiser"
x-dh-difficulty: 17
x-dh-thresholds: { major: 22, severe: 40 }
x-dh-hp: 7
x-dh-stress: 4
x-dh-attack-modifier: "+3"
x-dh-standard-attack: { name: "Spine Whip", range: "Very Close", damage: "3d10+1 mag" }
x-dh-experiences: ["Nocturnal +3"]
x-dh-features:
  - { name: "Specter", type: "Passive" }
  - { name: "Spectral Mount", type: "Passive" }
  - { name: "Bone Whip Strike", type: "Action" }
  - { name: "Death Glare", type: "Action" }
---

# Dullahan

**Tier 3 Bruiser**

A horse-mounted specter holding their own severed head in one hand and wielding a whip fashioned from a human spine in the other.

**Motives & Tactics:** Doom with a glance, gallop across water, kick with heavy hooves

| Difficulty | Thresholds | HP | Stress |
| :--- | :--- | :--- | :--- |
| 17 | 22/40 | 7 | 4 |

- **ATK:** +3
- **Spine Whip:** Very Close | 3d10+1 mag
- **Experience:** Nocturnal +3

## Features

- **Specter - Passive:** The Dullahan has resistance to physical damage. Mark a Stress to move up to Close range through solid objects.
- **Spectral Mount - Passive:** While atop their steed, the Dullahan can move up to Far range instead of Close range before taking an action. If the Dullahan is unhorsed, their mount disappears until you mark a Stress to summon it again. The Dullahan is [Vulnerable](../../../core-mechanics/conditions.md#vulnerable) while not on their horse.
- **Bone Whip Strike - Action:** Mark a Stress to make an attack against a target within Melee range. On a success, the target takes 4d4+10 direct physical damage and is [Vulnerable](../../../core-mechanics/conditions.md#vulnerable) until they clear a HP.
- **Death Glare - Action:** Spend a Fear to choose a PC within Far range. The target must make an Presence Reaction Roll (19). On a success, they mark a Stress. On a failure, they mark a HP and activate a Doom Countdown (4). It ticks down when the Dullahan is spotlighted. When it triggers, the target makes a death move. If the Dullahan is defeated or the PCs take a rest, all Doom Countdowns end.
