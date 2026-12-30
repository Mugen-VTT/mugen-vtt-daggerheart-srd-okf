---
type: Adversary
title: "Spellblade"
description: "A mercenary combining swordplay and magic to deadly effect."
tags: [adversary, tier-1, leader]
status: stable
generated: { by: antigravity/gemini, at: "2026-12-26T15:35:00Z" }
sources:
  - id: dh-srd-2.0
    resource: "Daggerheart System Reference Document 2.0 (2026-08-25), p. 110"
    title: Daggerheart System Reference Document 2.0
    author: "team:darrington-press"
    last_modified: "2026-08-25T00:00:00Z"
x-dh-tier: 1
x-dh-adversary-type: "Leader"
x-dh-difficulty: 14
x-dh-thresholds: { major: 8, severe: 14 }
x-dh-hp: 6
x-dh-stress: 3
x-dh-attack-modifier: "+3"
x-dh-standard-attack: { name: "Empowered Longsword", range: "Melee", damage: "1d8+4 phy/mag" }
x-dh-experiences: ["Magical Knowledge +2"]
x-dh-features:
  - { name: "Arcane Steel", type: "Passive" }
  - { name: "Suppressing Blast", type: "Action" }
  - { name: "Move as a Unit", type: "Action" }
  - { name: "Momentum", type: "Reaction" }
---

# Spellblade

**Tier 1 Leader**

A mercenary combining swordplay and magic to deadly effect.

**Motives & Tactics:** Blast, command, endure

| Difficulty | Thresholds | HP | Stress |
| :--- | :--- | :--- | :--- |
| 14 | 8/14 | 6 | 3 |

- **ATK:** +3
- **Empowered Longsword:** Melee | 1d8+4 phy/mag
- **Experience:** Magical Knowledge +2

## Features

- **Arcane Steel - Passive:** Damage dealt by the Spellblade’s standard attack is considered both physical and magic.
- **Suppressing Blast - Action:** Mark a Stress and target a group within Far range. All targets must succeed on an Agility Reaction Roll or take 1d8+2 magic damage. You gain a Fear for each target who marked HP from this attack.
- **Move as a Unit - Action:** Spend 2 Fear to spotlight up to five allies within Far range.
- **Momentum - Reaction:** When the Spellblade makes a successful attack against a PC, you gain a Fear.
