---
type: Adversary
title: "Bladed Guard"
description: "An armored guard bearing a sword and shield painted in the settlement’s colors."
tags: [adversary, tier-1, standard]
status: stable
generated: { by: antigravity/gemini, at: "2026-12-26T15:35:00Z" }
sources:
  - id: dh-srd-2.0
    resource: "Daggerheart System Reference Document 2.0 (2026-08-25), p. 101"
    title: Daggerheart System Reference Document 2.0
    author: "team:darrington-press"
    last_modified: "2026-08-25T00:00:00Z"
x-dh-tier: 1
x-dh-adversary-type: "Standard"
x-dh-difficulty: 12
x-dh-thresholds: { major: 5, severe: 9 }
x-dh-hp: 5
x-dh-stress: 2
x-dh-attack-modifier: "+1"
x-dh-standard-attack: { name: "Longsword", range: "Melee", damage: "1d6+1 phy" }
x-dh-experiences: ["Local Knowledge +3"]
x-dh-features:
  - { name: "Shield Wall", type: "Passive" }
  - { name: "Detain", type: "Action" }
---

# Bladed Guard

**Tier 1 Standard**

An armored guard bearing a sword and shield painted in the settlement’s colors.

**Motives & Tactics:** Arrest, close gates, make it through the day, pin down

| Difficulty | Thresholds | HP | Stress |
| :--- | :--- | :--- | :--- |
| 12 | 5/9 | 5 | 2 |

- **ATK:** +1
- **Longsword:** Melee | 1d6+1 phy
- **Experience:** Local Knowledge +3

## Features

- **Shield Wall - Passive:** A creature who tries to move within Very Close range of the Guard must succeed on an Agility Roll. If additional Bladed Guards are standing in a line alongside the first, and each is within Melee range of another guard in the line, the Difficulty increases by the total number of guards in that line.
- **Detain - Action:** Make an attack against a target within Very Close range. On a success, mark a Stress to Restrain the target until they break free with a successful attack, Finesse Roll, or Strength Roll.
