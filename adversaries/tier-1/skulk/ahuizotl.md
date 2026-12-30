---
type: Adversary
title: "Ahuizotl"
description: "A doglike ambush predator that has a clawed hand on the end of a long prehensile tail and drags victims into rivers to drown them."
tags: [adversary, tier-1, skulk]
status: stable
generated: { by: antigravity/gemini, at: "2026-12-26T15:35:00Z" }
sources:
  - id: dh-srd-2.0
    resource: "Daggerheart System Reference Document 2.0 (2026-08-25), p. 97"
    title: Daggerheart System Reference Document 2.0
    author: "team:darrington-press"
    last_modified: "2026-08-25T00:00:00Z"
x-dh-tier: 1
x-dh-adversary-type: "Skulk"
x-dh-difficulty: 12
x-dh-thresholds: { major: 5, severe: 9 }
x-dh-hp: 4
x-dh-stress: 3
x-dh-attack-modifier: "+2"
x-dh-standard-attack: { name: "Bite", range: "Melee", damage: "1d6+2 phy" }
x-dh-experiences: ["Stealth +2", "Swimming +2"]
x-dh-features:
  - { name: "Aquatic Attacker", type: "Passive" }
  - { name: "Tail Swat", type: "Action" }
  - { name: "Drag and Bag", type: "Action" }
---

# Ahuizotl

**Tier 1 Skulk**

A doglike ambush predator that has a clawed hand on the end of a long prehensile tail and drags victims into rivers to drown them.

**Motives & Tactics:** Ambush, drown, restrain

| Difficulty | Thresholds | HP | Stress |
| :--- | :--- | :--- | :--- |
| 12 | 5/9 | 4 | 3 |

- **ATK:** +2
- **Bite:** Melee | 1d6+2 phy
- **Experience:** Stealth +2, Swimming +2

## Features

- **Aquatic Attacker - Passive:** When the Ahuizotl attacks from the water, it has advantage on the attack and deals an extra 1d6 damage.
- **Tail Swat - Action:** Mark a Stress to make an attack against a target within Very Close range. On a success, deal 1d8+2 physical damage.
- **Drag and Bag - Action:** Spend a Fear to have the Ahuizotl grab a target within Close range with its tail, pull the target into Melee range, and temporarily Restrain them. The Ahuizotl has advantage on attacks against targets [Restrained](../../../core-mechanics/conditions.md#restrained) in this way.
