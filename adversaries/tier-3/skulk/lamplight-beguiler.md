---
type: Adversary
title: "Lamplight Beguiler"
description: "A huge aquatic creature that lures unwary prey into eating range with its dangling, shapeshifting head stalk."
tags: [adversary, tier-3, skulk]
status: stable
generated: { by: antigravity/gemini, at: "2026-12-26T15:35:00Z" }
sources:
  - id: dh-srd-2.0
    resource: "Daggerheart System Reference Document 2.0 (2026-08-25), p. 137"
    title: Daggerheart System Reference Document 2.0
    author: "team:darrington-press"
    last_modified: "2026-08-25T00:00:00Z"
x-dh-tier: 3
x-dh-adversary-type: "Skulk"
x-dh-difficulty: 16
x-dh-thresholds: { major: 16, severe: 32 }
x-dh-hp: 6
x-dh-stress: 5
x-dh-attack-modifier: "+3"
x-dh-standard-attack: { name: "Jaws", range: "Melee", damage: "3d8+2 phy" }
x-dh-experiences: ["Charm +3", "Secrets +3"]
x-dh-features:
  - { name: "Doppel-Dangler", type: "Action" }
  - { name: "Entice", type: "Action" }
  - { name: "Gulp", type: "Reaction" }
---

# Lamplight Beguiler

**Tier 3 Skulk**

A huge aquatic creature that lures unwary prey into eating range with its dangling, shapeshifting head stalk.

**Motives & Tactics:** Entice with secret knowledge, snap the trap shut, speak through a shapeshifted head stalk

| Difficulty | Thresholds | HP | Stress |
| :--- | :--- | :--- | :--- |
| 16 | 16/32 | 6 | 5 |

- **ATK:** +3
- **Jaws:** Melee | 3d8+2 phy
- **Experience:** Charm +3, Secrets +3

## Features

- **Doppel-Dangler - Action:** The membranous cluster at the end of the Beguiler’s head stalk can shapeshift into any humanoid form. Mark a Stress to choose a PC within Close range. Their player must tell you who their PC would find most trustworthy. The Beguiler’s head stalk transforms into that person and gains the ability to speak in their voice.
- **Entice - Action:** Spend a Fear to have the Beguiler make an alluring overture to a PC within Close range. The PC must succeed on a Presence Reaction Roll (18) or move into Melee range with the Beguiler. If the Beguiler’s head stalk is transformed into a person the PC would find trustworthy, they have disadvantage on the reaction roll.
- **Gulp - Reaction:** When a PC moves within Melee range, you can spend a Fear to make an attack roll against them. On a successful attack, the target takes 3d6 physical damage and is Swallowed. While Swallowed, the target is [Restrained](../../../core-mechanics/conditions.md#restrained) and takes 3d6 physical damage when the Beguiler takes the spotlight. The Beguiler disgorges all Swallowed creatures when it takes Major or Severe damage.
