---
type: Adversary
title: "Arch-Necromancer"
description: "A decaying mage adorned in dark, tattered robes."
tags: [adversary, tier-4, leader]
status: stable
generated: { by: antigravity/gemini, at: "2026-12-26T15:35:00Z" }
sources:
  - id: dh-srd-2.0
    resource: "Daggerheart System Reference Document 2.0 (2026-08-25), p. 145"
    title: Daggerheart System Reference Document 2.0
    author: "team:darrington-press"
    last_modified: "2026-08-25T00:00:00Z"
x-dh-tier: 4
x-dh-adversary-type: "Leader"
x-dh-difficulty: 21
x-dh-thresholds: { major: 33, severe: 66 }
x-dh-hp: 9
x-dh-stress: 8
x-dh-attack-modifier: "+6"
x-dh-standard-attack: { name: "Necrotic Blast", range: "Far", damage: "4d12+8 mag" }
x-dh-experiences: ["Forbidden Knowledge +3", "Wisdom of Centuries +3"]
x-dh-features:
  - { name: "Dance of Death", type: "Action" }
  - { name: "Beam of Decay", type: "Action" }
  - { name: "Open the Gates of Death", type: "Action" }
  - { name: "Not Today, My Dears", type: "Reaction" }
  - { name: "Your Life Is Mine", type: "Reaction" }
---

# Arch-Necromancer

**Tier 4 Leader**

A decaying mage adorned in dark, tattered robes.

**Motives & Tactics:** Corrupt, decay, flee to fight another day, resurrect

| Difficulty | Thresholds | HP | Stress |
| :--- | :--- | :--- | :--- |
| 21 | 33/66 | 9 | 8 |

- **ATK:** +6
- **Necrotic Blast:** Far | 4d12+8 mag
- **Experience:** Forbidden Knowledge +3, Wisdom of Centuries +3

## Features

- **Dance of Death - Action:** Mark a Stress to spotlight 1d4 allies. Attacks they make while spotlighted in this way deal half damage, or full damage if you spend a Fear.
- **Beam of Decay - Action:** Mark 2 Stress to cause all targets within Far range to make a Strength Reaction Roll. Targets who fail take 2d20+12 magic damage and you gain a Fear. Targets who succeed take half damage. A target who marks 2 or more HP must also mark 2 Stress and becomes [Vulnerable](../../../core-mechanics/conditions.md#vulnerable) until they roll with Hope.
- **Open the Gates of Death - Action:** Spend a Fear to summon a Zombie Legion, which appears at Close range and immediately takes the spotlight.
- **Not Today, My Dears - Reaction:** When the Necromancer has marked 7 or more of their HP, you can spend a Fear to have them teleport away to a safe location to recover. A PC who succeeds on an Instinct Roll can trace the teleportation magic to their destination.
- **Your Life Is Mine - Reaction:** Countdown (Loop 2d6). When the Necromancer has marked 6 or more of their HP, activate the countdown. When it triggers, deal 2d10+6 direct magic damage to a target within Close range. The Necromancer then clears a number of Stress or HP equal to the number of HP marked by the target from this attack.
