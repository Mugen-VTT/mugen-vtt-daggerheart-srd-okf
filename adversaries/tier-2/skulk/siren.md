---
type: Adversary
title: "Siren"
description: "A half-fish person with shimmering scales and an irresistible voice."
tags: [adversary, tier-2, skulk]
status: stable
generated: { by: antigravity/gemini, at: "2026-12-26T15:35:00Z" }
sources:
  - id: dh-srd-2.0
    resource: "Daggerheart System Reference Document 2.0 (2026-08-25), p. 128"
    title: Daggerheart System Reference Document 2.0
    author: "team:darrington-press"
    last_modified: "2026-08-25T00:00:00Z"
x-dh-tier: 2
x-dh-adversary-type: "Skulk"
x-dh-difficulty: 14
x-dh-thresholds: { major: 9, severe: 18 }
x-dh-hp: 5
x-dh-stress: 3
x-dh-attack-modifier: "+2"
x-dh-standard-attack: { name: "Distended Jaw Bite", range: "Melee", damage: "2d6+3 phy" }
x-dh-experiences: ["Song Repertoire +3"]
x-dh-features:
  - { name: "Captive Audience", type: "Passive" }
  - { name: "Enchanting Song", type: "Action" }
---

# Siren

**Tier 2 Skulk**

A half-fish person with shimmering scales and an irresistible voice.

**Motives & Tactics:** Consume, lure prey, subdue with song

| Difficulty | Thresholds | HP | Stress |
| :--- | :--- | :--- | :--- |
| 14 | 9/18 | 5 | 3 |

- **ATK:** +2
- **Distended Jaw Bite:** Melee | 2d6+3 phy
- **Experience:** Song Repertoire +3

## Features

- **Captive Audience - Passive:** If the Siren makes a standard attack against a target Entranced by their song, the attack deals 2d10+1 damage instead of their standard damage.
- **Enchanting Song - Action:** Spend a Fear to sing a song that affects all targets within Close range. Targets must succeed on an Instinct Reaction Roll or become Entranced until they mark 2 Stress. Other Sirens within Close range of the target can mark a Stress to each add a +1 bonus to the Difficulty of the reaction roll. While Entranced, a target can’t act and is [Vulnerable](../../../core-mechanics/conditions.md#vulnerable).
