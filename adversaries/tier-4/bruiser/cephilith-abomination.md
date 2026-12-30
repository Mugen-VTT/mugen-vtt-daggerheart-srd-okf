---
type: Adversary
title: "Cephilith Abomination"
description: "A lumbering, bog-grown frog beast that has tadpolelike leeches visibly wriggling underneath their translucent skin."
tags: [adversary, tier-4, bruiser]
status: stable
generated: { by: antigravity/gemini, at: "2026-12-26T15:35:00Z" }
sources:
  - id: dh-srd-2.0
    resource: "Daggerheart System Reference Document 2.0 (2026-08-25), p. 145"
    title: Daggerheart System Reference Document 2.0
    author: "team:darrington-press"
    last_modified: "2026-08-25T00:00:00Z"
x-dh-tier: 4
x-dh-adversary-type: "Bruiser"
x-dh-difficulty: 19
x-dh-thresholds: { major: 35, severe: 70 }
x-dh-hp: 7
x-dh-stress: 5
x-dh-attack-modifier: "+4"
x-dh-standard-attack: { name: "Meaty Fists", range: "Melee", damage: "4d10+10 phy" }
x-dh-experiences: ["Brute +3"]
x-dh-features:
  - { name: "Toxic Skin", type: "Passive" }
  - { name: "Bear Hug", type: "Action" }
  - { name: "Crunch!", type: "Action" }
  - { name: "Tongue Attack", type: "Action" }
  - { name: "Burrowing Leechpoles", type: "Reaction" }
---

# Cephilith Abomination

**Tier 4 Bruiser**

A lumbering, bog-grown frog beast that has tadpolelike leeches visibly wriggling underneath their translucent skin.

**Motives & Tactics:** Do the heavy lifting, leap menacingly, move surprisingly fast, smash and grab

| Difficulty | Thresholds | HP | Stress |
| :--- | :--- | :--- | :--- |
| 19 | 35/70 | 7 | 5 |

- **ATK:** +4
- **Meaty Fists:** Melee | 4d10+10 phy
- **Experience:** Brute +3

## Features

- **Toxic Skin - Passive:** A PC who comes into physical contact with the Abomination must roll a d6. On a result of 3 or lower, the PC must mark an Armor Slot or 2 HP.
- **Bear Hug - Action:** Mark a Stress to make a standard attack against a target within Melee range. On a success, the target takes standard damage and is Grappled until they escape with a successful Strength Roll. While Grappled, the target is [Vulnerable](../../../core-mechanics/conditions.md#vulnerable) and [Restrained](../../../core-mechanics/conditions.md#restrained).
- **Crunch! - Action:** Spend a Fear to deal 4d12 direct physical damage to a creature Grappled by the Abomination.
- **Tongue Attack - Action:** Spend a Fear to have the Abomination pull a target within Far range into Melee range, then immediately spotlight the Abomination again.
- **Burrowing Leechpoles - Reaction:** When the Abomination takes Major or greater damage, their skin erupts in an explosion of subcutaneous wrigglers. Each PC within Close range must make an Agility Reaction Roll. Targets who fail are covered in 2d4 leechpoles, which burrow under their skin. Until the leechpoles are dug out with a successful Finesse Roll (21), any damage the target takes gains a +1 bonus for each leechpole under their skin.
