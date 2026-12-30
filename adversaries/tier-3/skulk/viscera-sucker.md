---
type: Adversary
title: "Viscera Sucker"
description: "A vampiric demon whose upper body detaches at sundown to fly through nearby villages in search of victims. It has a winged upper body with hanging entrails."
tags: [adversary, tier-3, skulk]
status: stable
generated: { by: antigravity/gemini, at: "2026-12-26T15:35:00Z" }
sources:
  - id: dh-srd-2.0
    resource: "Daggerheart System Reference Document 2.0 (2026-08-25), p. 143"
    title: Daggerheart System Reference Document 2.0
    author: "team:darrington-press"
    last_modified: "2026-08-25T00:00:00Z"
x-dh-tier: 3
x-dh-adversary-type: "Skulk"
x-dh-difficulty: 14
x-dh-thresholds: { major: 16, severe: 30 }
x-dh-hp: 5
x-dh-stress: 3
x-dh-attack-modifier: "+2"
x-dh-standard-attack: { name: "Long Nails", range: "Melee", damage: "2d6+7 phy" }
x-dh-experiences: ["Flying +3"]
x-dh-features:
  - { name: "Join or Die", type: "Passive" }
  - { name: "Entangling Entrails", type: "Action" }
  - { name: "Lifesuck", type: "Action" }
---

# Viscera Sucker

**Tier 3 Skulk**

A vampiric demon whose upper body detaches at sundown to fly through nearby villages in search of victims. It has a winged upper body with hanging entrails.

**Motives & Tactics:** Clamp onto prey, suck blood, tear in half

| Difficulty | Thresholds | HP | Stress |
| :--- | :--- | :--- | :--- |
| 14 | 16/30 | 5 | 3 |

- **ATK:** +2
- **Long Nails:** Melee | 2d6+7 phy
- **Experience:** Flying +3

## Features

- **Join or Die - Passive:** The Viscera Sucker dies if it hasn’t reconnected its upper and lower halves by dawn.
- **Entangling Entrails - Action:** Spend a Fear to have the Viscera Sucker latch onto a target within Very Close range, Restraining them until they escape with a successful Strength Roll (16).
- **Lifesuck - Action:** Mark a Stress to have the Viscera Sucker drink blood from a [Restrained](../../../core-mechanics/conditions.md#restrained) target within Melee range. The target marks a HP, and the Viscera Sucker clears a HP.
