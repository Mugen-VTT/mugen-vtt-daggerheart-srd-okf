---
type: Adversary
title: "Skeleton Knight"
description: "A large armored skeleton with a huge blade."
tags: [adversary, tier-1, bruiser]
status: stable
generated: { by: antigravity/gemini, at: "2026-12-26T15:35:00Z" }
sources:
  - id: dh-srd-2.0
    resource: "Daggerheart System Reference Document 2.0 (2026-08-25), p. 109"
    title: Daggerheart System Reference Document 2.0
    author: "team:darrington-press"
    last_modified: "2026-08-25T00:00:00Z"
x-dh-tier: 1
x-dh-adversary-type: "Bruiser"
x-dh-difficulty: 13
x-dh-thresholds: { major: 7, severe: 13 }
x-dh-hp: 5
x-dh-stress: 2
x-dh-attack-modifier: "+2"
x-dh-standard-attack: { name: "Rusty Greatsword", range: "Melee", damage: "1d10+2 phy" }
x-dh-features:
  - { name: "Terrifying", type: "Passive" }
  - { name: "Cut to the Bone", type: "Action" }
  - { name: "Dig Two Graves", type: "Reaction" }
---

# Skeleton Knight

**Tier 1 Bruiser**

A large armored skeleton with a huge blade.

**Motives & Tactics:** Cut down the living, steal skin, wreak havoc

| Difficulty | Thresholds | HP | Stress |
| :--- | :--- | :--- | :--- |
| 13 | 7/13 | 5 | 2 |

- **ATK:** +2
- **Rusty Greatsword:** Melee | 1d10+2 phy

## Features

- **Terrifying - Passive:** When the Knight makes a successful attack, all PCs within Close range lose a Hope and you gain a Fear.
- **Cut to the Bone - Action:** Mark a Stress to make an attack against all targets within Very Close range. Targets the Knight succeeds against take 1d8+2 physical damage and must mark a Stress.
- **Dig Two Graves - Reaction:** When the Knight is defeated, they make an attack against a target within Very Close range (prioritizing the creature who killed them). On a success, the target takes 1d4+8 physical damage and loses 1d4 Hope.
