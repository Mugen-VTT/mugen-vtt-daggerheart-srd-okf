---
type: Adversary
title: "Redcap Butcher"
description: "A halfling-sized fey creature who hacks their victims apart with a variety of cutting implements. They wear a conical red hat sealed on their head with candle wax."
tags: [adversary, tier-1, standard]
status: stable
generated: { by: antigravity/gemini, at: "2026-12-26T15:35:00Z" }
sources:
  - id: dh-srd-2.0
    resource: "Daggerheart System Reference Document 2.0 (2026-08-25), p. 108"
    title: Daggerheart System Reference Document 2.0
    author: "team:darrington-press"
    last_modified: "2026-08-25T00:00:00Z"
x-dh-tier: 1
x-dh-adversary-type: "Standard"
x-dh-difficulty: 12
x-dh-thresholds: { major: 5, severe: 10 }
x-dh-hp: 4
x-dh-stress: 3
x-dh-attack-modifier: "+1"
x-dh-standard-attack: { name: "Meat Cleaver", range: "Melee", damage: "1d8+1 phy" }
x-dh-experiences: ["Scurry +2"]
x-dh-features:
  - { name: "Chop Happy", type: "Action" }
  - { name: "Knife Thrower", type: "Action" }
---

# Redcap Butcher

**Tier 1 Standard**

A halfling-sized fey creature who hacks their victims apart with a variety of cutting implements. They wear a conical red hat sealed on their head with candle wax.

**Motives & Tactics:** Grin disconcertingly, hack and slash, scramble

| Difficulty | Thresholds | HP | Stress |
| :--- | :--- | :--- | :--- |
| 12 | 5/10 | 4 | 3 |

- **ATK:** +1
- **Meat Cleaver:** Melee | 1d8+1 phy
- **Experience:** Scurry +2

## Features

- **Chop Happy - Action:** Mark a Stress to make a standard attack against up to three targets. For each target who marks HP, you gain a Fear.
- **Knife Thrower - Action:** Mark a Stress to make a standard attack against a target within Far range. If the Butcher is [Hidden](../../../core-mechanics/conditions.md#hidden), they make the attack with advantage.
