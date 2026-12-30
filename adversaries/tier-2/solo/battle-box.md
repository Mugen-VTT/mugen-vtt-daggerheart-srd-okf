---
type: Adversary
title: "Battle Box"
description: "A cube-shaped construct with a different rune on each of their six sides."
tags: [adversary, tier-2, solo]
status: stable
generated: { by: antigravity/gemini, at: "2026-12-26T15:35:00Z" }
sources:
  - id: dh-srd-2.0
    resource: "Daggerheart System Reference Document 2.0 (2026-08-25), p. 115"
    title: Daggerheart System Reference Document 2.0
    author: "team:darrington-press"
    last_modified: "2026-08-25T00:00:00Z"
x-dh-tier: 2
x-dh-adversary-type: "Solo"
x-dh-difficulty: 15
x-dh-thresholds: { major: 10, severe: 20 }
x-dh-hp: 8
x-dh-stress: 6
x-dh-attack-modifier: "+2"
x-dh-standard-attack: { name: "Slam", range: "Melee", damage: "2d6+3 phy" }
x-dh-experiences: ["Camouflage +2"]
x-dh-features:
  - { name: "Relentless (2)", type: "Passive" }
  - { name: "Randomized Tactics", type: "Action" }
  - { name: "Overcharge", type: "Reaction" }
  - { name: "Death Quake", type: "Reaction" }
---

# Battle Box

**Tier 2 Solo**

A cube-shaped construct with a different rune on each of their six sides.

**Motives & Tactics:** Change tactics, trample foes, wait in disguise

| Difficulty | Thresholds | HP | Stress |
| :--- | :--- | :--- | :--- |
| 15 | 10/20 | 8 | 6 |

- **ATK:** +2
- **Slam:** Melee | 2d6+3 phy
- **Experience:** Camouflage +2

## Features

- **Relentless (2) - Passive:** The Box can be spotlighted up to two times per GM turn. Spend Fear as usual to spotlight them.
- **Randomized Tactics - Action:** Mark a Stress and roll a d6. The Box uses the corresponding move: 1. Mana Beam. The Box fires a searing beam. Make an attack against a target within Far range. On a success, deal 2d10+2 magic damage. 2. Fire Jets. The Box shoots into the air, spinning and releasing jets of flame. Make an attack against all targets within Close range. Targets the Box succeeds against take 2d8 physical damage. 3. Trample. The Box rockets around erratically. Make an attack against all PCs within Close range. Targets the Box succeeds against take 1d6+5 physical damage and are [Vulnerable](../../../core-mechanics/conditions.md#vulnerable) until their next roll with Hope. 4. Shocking Gas. The Box sprays out a silver gas sparking with lightning. All targets within Close range must succeed on a Finesse Reaction Roll or mark 3 Stress. 5. Stunning Clap. The Box leaps and their sides clap, creating a small sonic boom. All targets within Very Close range must succeed on a Strength Reaction Roll or become [Vulnerable](../../../core-mechanics/conditions.md#vulnerable) until the cube is defeated. 6. Psionic Whine. The Box releases a cluster of mechanical bees whose buzz rattles mortal minds. All targets within Close range must succeed on a Presence Reaction Roll or take 2d4+9 direct magic damage.
- **Overcharge - Reaction:** Before rolling damage for the Box’s attack, you can mark a Stress to add a d6 to the damage roll. Additionally, you gain a Fear.
- **Death Quake - Reaction:** When the Box marks their last HP, the magic powering them ruptures in an explosion of force. All targets within Close range must succeed on an Instinct Reaction Roll or take 2d8+1 magic damage.
