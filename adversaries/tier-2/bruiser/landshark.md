---
type: Adversary
title: "Landshark"
description: "A quadrupedal shark that swims through the ground."
tags: [adversary, tier-2, bruiser]
status: stable
generated: { by: antigravity/gemini, at: "2026-12-26T15:35:00Z" }
sources:
  - id: dh-srd-2.0
    resource: "Daggerheart System Reference Document 2.0 (2026-08-25), p. 125"
    title: Daggerheart System Reference Document 2.0
    author: "team:darrington-press"
    last_modified: "2026-08-25T00:00:00Z"
x-dh-tier: 2
x-dh-adversary-type: "Bruiser"
x-dh-difficulty: 14
x-dh-thresholds: { major: 14, severe: 25 }
x-dh-hp: 7
x-dh-stress: 3
x-dh-attack-modifier: "+2"
x-dh-standard-attack: { name: "Toothy Maw", range: "Very Close", damage: "2d10+2 phy" }
x-dh-experiences: ["Subterranean +3", "Bloodthirsty +2"]
x-dh-features:
  - { name: "Burrowing", type: "Passive" }
  - { name: "Thick-Skinned", type: "Passive" }
  - { name: "Rending Chomp", type: "Reaction" }
---

# Landshark

**Tier 2 Bruiser**

A quadrupedal shark that swims through the ground.

**Motives & Tactics:** Burrow, burst out of the ground, circle prey

| Difficulty | Thresholds | HP | Stress |
| :--- | :--- | :--- | :--- |
| 14 | 14/25 | 7 | 3 |

- **ATK:** +2
- **Toothy Maw:** Very Close | 2d10+2 phy
- **Experience:** Subterranean +3, Bloodthirsty +2

## Features

- **Burrowing - Passive:** The Landshark can move through the ground as easily as over it. When the Landshark moves, it can choose to burrow or surface. While underground, the Landshark has resistance to all damage but can’t attack.
- **Thick-Skinned - Passive:** When the Landshark would be forced to mark any number of HP, you can mark an equal number of Stress instead.
- **Rending Chomp - Reaction:** When the Landshark makes a successful attack against a PC within Melee range, you can spend a Fear to force the target to mark an Armor Slot without receiving its benefits (they can still use armor to reduce the damage).
