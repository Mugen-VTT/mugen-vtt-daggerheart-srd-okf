---
type: Adversary
title: "Redcap Breaker"
description: "A large, brutish fey creature who has a conical red cap sealed on their head with candle wax."
tags: [adversary, tier-1, bruiser]
status: stable
generated: { by: antigravity/gemini, at: "2026-12-26T15:35:00Z" }
sources:
  - id: dh-srd-2.0
    resource: "Daggerheart System Reference Document 2.0 (2026-08-25), p. 108"
    title: Daggerheart System Reference Document 2.0
    author: "team:darrington-press"
    last_modified: "2026-08-25T00:00:00Z"
x-dh-tier: 1
x-dh-adversary-type: "Bruiser"
x-dh-difficulty: 13
x-dh-thresholds: { major: 8, severe: 15 }
x-dh-hp: 6
x-dh-stress: 3
x-dh-attack-modifier: "+1"
x-dh-standard-attack: { name: "Wooden Mallet", range: "Melee", damage: "1d12+2 phy" }
x-dh-experiences: ["Bones +2"]
x-dh-features:
  - { name: "Backbreaker", type: "Action" }
  - { name: "Kneecapper", type: "Reaction" }
---

# Redcap Breaker

**Tier 1 Bruiser**

A large, brutish fey creature who has a conical red cap sealed on their head with candle wax.

**Motives & Tactics:** Beat chest and bellow, ragdoll puny enemies, rush forward recklessly

| Difficulty | Thresholds | HP | Stress |
| :--- | :--- | :--- | :--- |
| 13 | 8/15 | 6 | 3 |

- **ATK:** +1
- **Wooden Mallet:** Melee | 1d12+2 phy
- **Experience:** Bones +2

## Features

- **Backbreaker - Action:** Mark a Stress to make an attack against a target within Melee range. On a success, deal 3d4+10 physical damage. A target who marks HP from this attack is [Restrained](../../../core-mechanics/conditions.md#restrained) until they clear a HP.
- **Kneecapper - Reaction:** When the Breaker makes a successful standard attack, you can spend a Fear to make the target temporarily [Vulnerable](../../../core-mechanics/conditions.md#vulnerable).
