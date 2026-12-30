---
type: Adversary
title: "Masked Thief"
description: "A cunning thief with acrobatic skill and a flair for the dramatic."
tags: [adversary, tier-2, skulk]
status: stable
generated: { by: antigravity/gemini, at: "2026-12-26T15:35:00Z" }
sources:
  - id: dh-srd-2.0
    resource: "Daggerheart System Reference Document 2.0 (2026-08-25), p. 126"
    title: Daggerheart System Reference Document 2.0
    author: "team:darrington-press"
    last_modified: "2026-08-25T00:00:00Z"
x-dh-tier: 2
x-dh-adversary-type: "Skulk"
x-dh-difficulty: 14
x-dh-thresholds: { major: 8, severe: 17 }
x-dh-hp: 4
x-dh-stress: 5
x-dh-attack-modifier: "+3"
x-dh-standard-attack: { name: "Backsword", range: "Melee", damage: "2d8+3 phy" }
x-dh-experiences: ["Acrobatics +3"]
x-dh-features:
  - { name: "Quick Hands", type: "Action" }
  - { name: "Escape Plan", type: "Action" }
---

# Masked Thief

**Tier 2 Skulk**

A cunning thief with acrobatic skill and a flair for the dramatic.

**Motives & Tactics:** Evade, hide, pilfer, profit

| Difficulty | Thresholds | HP | Stress |
| :--- | :--- | :--- | :--- |
| 14 | 8/17 | 4 | 5 |

- **ATK:** +3
- **Backsword:** Melee | 2d8+3 phy
- **Experience:** Acrobatics +3

## Features

- **Quick Hands - Action:** Make an attack against a target within Melee range. On a success, deal 1d8+2 physical damage and the Thief steals one item or consumable from the target’s inventory.
- **Escape Plan - Action:** Mark a Stress to reveal a snare trap set anywhere on the battlefield by the Thief. All targets within Very Close range of the trap must succeed on an Agility Reaction Roll (13) or be pulled off their feet and suspended upside down. A target is [Restrained](../../../core-mechanics/conditions.md#restrained) and [Vulnerable](../../../core-mechanics/conditions.md#vulnerable) until they break free, ending both conditions, with a successful Finesse or Strength Roll (13).
