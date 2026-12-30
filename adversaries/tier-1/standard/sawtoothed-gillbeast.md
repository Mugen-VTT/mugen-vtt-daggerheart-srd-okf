---
type: Adversary
title: "Sawtoothed Gillbeast"
description: "A stocky fish creature that has rows of razor-sharp teeth."
tags: [adversary, tier-1, standard]
status: stable
generated: { by: antigravity/gemini, at: "2026-12-26T15:35:00Z" }
sources:
  - id: dh-srd-2.0
    resource: "Daggerheart System Reference Document 2.0 (2026-08-25), p. 109"
    title: Daggerheart System Reference Document 2.0
    author: "team:darrington-press"
    last_modified: "2026-08-25T00:00:00Z"
x-dh-tier: 1
x-dh-adversary-type: "Standard"
x-dh-difficulty: 12
x-dh-thresholds: { major: 5, severe: 10 }
x-dh-hp: 4
x-dh-stress: 2
x-dh-attack-modifier: "+1"
x-dh-standard-attack: { name: "Waterlogged Weaponry", range: "Close", damage: "1d8+1 phy" }
x-dh-experiences: ["Aquatic +2"]
x-dh-features:
  - { name: "Ka-Chomp", type: "Action" }
  - { name: "Feeding Frenzy", type: "Reaction" }
  - { name: "Scaly", type: "Reaction" }
---

# Sawtoothed Gillbeast

**Tier 1 Standard**

A stocky fish creature that has rows of razor-sharp teeth.

**Motives & Tactics:** Clamber ashore, hit and run, peek above the waterline

| Difficulty | Thresholds | HP | Stress |
| :--- | :--- | :--- | :--- |
| 12 | 5/10 | 4 | 2 |

- **ATK:** +1
- **Waterlogged Weaponry:** Close | 1d8+1 phy
- **Experience:** Aquatic +2

## Features

- **Ka-Chomp - Action:** Mark a Stress to attack a target within Melee range. On a success, the target takes 1d12 physical damage and must mark an Armor Slot without gaining its benefit (they can still use armor to reduce the damage).
- **Feeding Frenzy - Reaction:** When a creature marks HP, you can spend a Fear to spotlight all Sawtoothed Gillbeasts within Very Close range of them. Those Gillbeasts move into Melee range of the creature and each make a standard attack against them. If any attacks succeed, combine their damage.
- **Scaly - Reaction:** When the Gillbeast would mark any number of HP, roll a d6. On a result of 6, you can mark a Stress instead.
