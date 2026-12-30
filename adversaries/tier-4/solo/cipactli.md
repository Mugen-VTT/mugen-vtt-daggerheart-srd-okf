---
type: Adversary
title: "Cipactli"
description: "A gargantuan crocodile that has a body covered in a patchwork of fish scales, toad skin, and dozens of hungry mouths."
tags: [adversary, tier-4, solo]
status: stable
generated: { by: antigravity/gemini, at: "2026-12-26T15:35:00Z" }
sources:
  - id: dh-srd-2.0
    resource: "Daggerheart System Reference Document 2.0 (2026-08-25), p. 146"
    title: Daggerheart System Reference Document 2.0
    author: "team:darrington-press"
    last_modified: "2026-08-25T00:00:00Z"
x-dh-tier: 4
x-dh-adversary-type: "Solo"
x-dh-difficulty: 20
x-dh-thresholds: { major: 35, severe: 60 }
x-dh-hp: 8
x-dh-stress: 5
x-dh-attack-modifier: "+8"
x-dh-standard-attack: { name: "Bite", range: "Close", damage: "4d8+12 phy" }
x-dh-experiences: ["Hungry +3", "Primordial +3"]
x-dh-features:
  - { name: "Relentless (3)", type: "Passive" }
  - { name: "Many Mouths", type: "Action" }
  - { name: "Frenzied Feeding", type: "Action" }
  - { name: "Quaking Footfalls", type: "Action" }
  - { name: "Lifeblooded", type: "Reaction" }
  - { name: "Verdant Explosion", type: "Reaction" }
---

# Cipactli

**Tier 4 Solo**

A gargantuan crocodile that has a body covered in a patchwork of fish scales, toad skin, and dozens of hungry mouths.

**Motives & Tactics:** Consume, reshape the land, trample

| Difficulty | Thresholds | HP | Stress |
| :--- | :--- | :--- | :--- |
| 20 | 35/60 | 8 | 5 |

- **ATK:** +8
- **Bite:** Close | 4d8+12 phy
- **Experience:** Hungry +3, Primordial +3

## Features

- **Relentless (3) - Passive:** The Cipactli can be spotlighted up to three times per GM turn. Spend Fear as usual to spotlight it.
- **Many Mouths - Action:** Mark a Stress to make a standard attack against all targets within Very Close range. Targets the Cipactli succeeds against must also mark a Stress.
- **Frenzied Feeding - Action:** Spend a Fear to force all PCs within Close range to succeed on an Instinct Reaction Roll or take 4d6 direct physical damage. The Cipactli clears a HP for each creature who took Severe damage from this attack.
- **Quaking Footfalls - Action:** Mark a Stress to force each PC within Far range to make an Agility Reaction Roll. Targets who fail must mark 2 Stress and are [Vulnerable](../../../core-mechanics/conditions.md#vulnerable) until they take damage. Targets who succeed must mark a Stress.
- **Lifeblooded - Reaction:** When the Cipactli takes Severe damage, its blood splashes to the ground and instantly erupts into a jungle. All creatures within Close range are temporarily [Restrained](../../../core-mechanics/conditions.md#restrained).
- **Verdant Explosion - Reaction:** When the Cipactli marks its last HP, its body erupts into dense vegetation that overtakes the landscape.
