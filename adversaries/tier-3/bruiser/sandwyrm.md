---
type: Adversary
title: "Sandwyrm"
description: "A gargantuan burrowing worm that has armor plating and gnashing jaws. This intelligent and opportunistic hunter can swim through sand as quickly as a cheetah runs on land."
tags: [adversary, tier-3, bruiser]
status: stable
generated: { by: antigravity/gemini, at: "2026-12-26T15:35:00Z" }
sources:
  - id: dh-srd-2.0
    resource: "Daggerheart System Reference Document 2.0 (2026-08-25), p. 139"
    title: Daggerheart System Reference Document 2.0
    author: "team:darrington-press"
    last_modified: "2026-08-25T00:00:00Z"
x-dh-tier: 3
x-dh-adversary-type: "Bruiser"
x-dh-difficulty: 17
x-dh-thresholds: { major: 21, severe: 40 }
x-dh-hp: 6
x-dh-stress: 3
x-dh-attack-modifier: "+1"
x-dh-standard-attack: { name: "Bite", range: "Very Close", damage: "3d8+4 phy" }
x-dh-experiences: ["Tremor Sense +4"]
x-dh-features:
  - { name: "Venomous Tail Stinger", type: "Action" }
  - { name: "Devour", type: "Action" }
  - { name: "Hungry, Not Stupid", type: "Reaction" }
---

# Sandwyrm

**Tier 3 Bruiser**

A gargantuan burrowing worm that has armor plating and gnashing jaws. This intelligent and opportunistic hunter can swim through sand as quickly as a cheetah runs on land.

**Motives & Tactics:** Ambush from below, eat and leave, tunnel and erupt, use both ends

| Difficulty | Thresholds | HP | Stress |
| :--- | :--- | :--- | :--- |
| 17 | 21/40 | 6 | 3 |

- **ATK:** +1
- **Bite:** Very Close | 3d8+4 phy
- **Experience:** Tremor Sense +4

## Features

- **Venomous Tail Stinger - Action:** Mark a Stress to attack a target within Close range. On a success, the target takes 3d10+2 physical damage and must succeed on a Strength Reaction Roll or become [Restrained](../../../core-mechanics/conditions.md#restrained) and [Vulnerable](../../../core-mechanics/conditions.md#vulnerable) until they roll with Hope.
- **Devour - Action:** Make an attack against a target within Melee range. On a success, the Sandwyrm Swallows the target. While Swallowed, the target is [Restrained](../../../core-mechanics/conditions.md#restrained) and marks a HP when the Sandwyrm is spotlighted. The Sandwyrm disgorges all Swallowed creatures when it takes Major or greater damage.
- **Hungry, Not Stupid - Reaction:** When the Sandwyrm marks half its HP or Swallows a creature, roll a d6. On a result of 3 or lower, the Sandwyrm retreats to safety.
