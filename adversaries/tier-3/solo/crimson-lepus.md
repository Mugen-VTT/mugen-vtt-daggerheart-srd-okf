---
type: Adversary
title: "Crimson Lepus"
description: "A red-eyed rabbit that thinks only of murder."
tags: [adversary, tier-3, solo]
status: stable
generated: { by: antigravity/gemini, at: "2026-12-26T15:35:00Z" }
sources:
  - id: dh-srd-2.0
    resource: "Daggerheart System Reference Document 2.0 (2026-08-25), p. 132"
    title: Daggerheart System Reference Document 2.0
    author: "team:darrington-press"
    last_modified: "2026-08-25T00:00:00Z"
x-dh-tier: 3
x-dh-adversary-type: "Solo"
x-dh-difficulty: 18
x-dh-thresholds: { major: 20, severe: 35 }
x-dh-hp: 10
x-dh-stress: 6
x-dh-attack-modifier: "+3"
x-dh-standard-attack: { name: "Leaping Bite", range: "Very Close", damage: "3d20 phy" }
x-dh-experiences: ["Vicious +4"]
x-dh-features:
  - { name: "Relentless (3)", type: "Passive" }
  - { name: "“Awww...”", type: "Passive" }
  - { name: "Terrifying", type: "Passive" }
  - { name: "Leaping Jugular Strike", type: "Action" }
  - { name: "Evasive", type: "Reaction" }
  - { name: "“Run Away!”", type: "Reaction" }
---

# Crimson Lepus

**Tier 3 Solo**

A red-eyed rabbit that thinks only of murder.

**Motives & Tactics:** Be cute, go for the throat, hop around

| Difficulty | Thresholds | HP | Stress |
| :--- | :--- | :--- | :--- |
| 18 | 20/35 | 10 | 6 |

- **ATK:** +3
- **Leaping Bite:** Very Close | 3d20 phy
- **Experience:** Vicious +4

## Features

- **Relentless (3) - Passive:** The Lepus can be spotlighted up to three times per GM turn. Spend Fear as usual to spotlight it.
- **“Awww...” - Passive:** When the Lepus first appears, it is Too Cute. To attack a Too Cute creature, a PC must succeed on an Instinct Reaction Roll (20). Clear the Too Cute condition if a PC deals damage to the Lepus or if the Lepus attacks a PC.
- **Terrifying - Passive:** When the Lepus makes a successful attack, all PCs within Close range lose a Hope, and you gain a Fear.
- **Leaping Jugular Strike - Action:** Spend a Fear to have the Lepus leap into Melee range of a target within Far range and make an attack against them. On a success, deal 3d20 direct physical damage. If the target marks HP from this attack, they become [Vulnerable](../../../core-mechanics/conditions.md#vulnerable) until they clear a HP.
- **Evasive - Reaction:** When the Lepus would take damage, roll a d6. On a 4 or higher, halve the damage. If the damage was already halved, the Lepus takes no damage.
- **“Run Away!” - Reaction:** When a PC with no Hope takes the spotlight within Very Far range of the Lepus, the PC must succeed on a Presence Reaction Roll or use their action to flee the battlefield until they spend a Hope to return.
