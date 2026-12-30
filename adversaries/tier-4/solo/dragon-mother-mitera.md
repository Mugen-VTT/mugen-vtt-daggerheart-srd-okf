---
type: Adversary
title: "Dragon Mother Mitera"
description: "A gargantuan seven-headed dragon with dazzling diamond scales that shine with every color of the rainbow."
tags: [adversary, tier-4, solo]
status: stable
generated: { by: antigravity/gemini, at: "2026-12-26T15:35:00Z" }
sources:
  - id: dh-srd-2.0
    resource: "Daggerheart System Reference Document 2.0 (2026-08-25), p. 148"
    title: Daggerheart System Reference Document 2.0
    author: "team:darrington-press"
    last_modified: "2026-08-25T00:00:00Z"
x-dh-tier: 4
x-dh-adversary-type: "Solo"
x-dh-difficulty: 16
x-dh-thresholds: { major: 35, severe: 65 }
x-dh-hp: 12
x-dh-stress: 10
x-dh-attack-modifier: "+8"
x-dh-standard-attack: { name: "Bite & Slash", range: "Close", damage: "4d10+10 phy" }
x-dh-experiences: ["Ancient +5"]
x-dh-features:
  - { name: "Relentless (3)", type: "Passive" }
  - { name: "Diamond Hide", type: "Passive" }
  - { name: "Elemental Breath", type: "Action" }
  - { name: "Tail Swipe", type: "Action" }
  - { name: "Fearsome", type: "Reaction" }
  - { name: "Seven-Headed", type: "Reaction" }
---

# Dragon Mother Mitera

**Tier 4 Solo**

A gargantuan seven-headed dragon with dazzling diamond scales that shine with every color of the rainbow.

**Motives & Tactics:** Birth destruction, control the battlefield, fly, repel invaders, use all available options

| Difficulty | Thresholds | HP | Stress |
| :--- | :--- | :--- | :--- |
| 16 | 35/65 | 12 | 10 |

- **ATK:** +8
- **Bite & Slash:** Close | 4d10+10 phy
- **Experience:** Ancient +5

## Features

- **Relentless (3) - Passive:** Mitera can be spotlighted up to three times per GM turn. Spend Fear as usual to spotlight her.
- **Diamond Hide - Passive:** Countdown (7). When Mitera first appears, activate the countdown. Mitera gains a bonus to her Difficulty equal to the countdown die’s current value. It ticks down from Mitera’s “Seven-Headed” feature. When the countdown triggers, Mitera becomes [Vulnerable](../../../core-mechanics/conditions.md#vulnerable) and gains a +2 bonus to attack rolls.
- **Elemental Breath - Action:** Mark a Stress to have Mitera unleash elemental energy from one head of your choice: 1. Fire. Deal 4d12 magic damage to 1d4+1 targets within Close range. Targets who take damage must mark an Armor Slot or 2 additional HP. 2. Lightning. Deal 4d12 magic damage to 1d6 targets within Far range, so long as each target beyond the first is within Close range of the previous target. 3. Acid. Each PC in front of Mitera within Close range must make an Agility Reaction Roll. Targets who fail must mark 2 Armor Slots and 2 HP. Targets who succeed must mark an Armor Slot and a HP. 4. Poison. A miasma of toxic swamp gas Sickens all targets within Close range of Mitera. While Sickened, a target has disadvantage on action rolls until they mark 1d4 Stress to clear the condition. 5. Ice. Each target in front of Mitera within Close range takes 4d8+8 magic damage and is [Restrained](../../../core-mechanics/conditions.md#restrained) by ice until they break free with a successful Strength Roll. Additionally, this area freezes over and a PC must succeed on an Agility Reaction Roll to move through it. 6. Darkness. A cloud of magical shadow fills an area within Close range. Creatures inside the cloud except for Mitera are [Vulnerable](../../../core-mechanics/conditions.md#vulnerable) and have disadvantage on action rolls that rely on sight. The cloud dissipates when this Elemental Breath option is removed by Mitera’s “Seven-Headed” feature. 7. Light. A beam of pure light energy deals 28 direct magic damage to each creature in a line within Very Far range.
- **Tail Swipe - Action:** Spend a Fear to attack all targets within Close range. Targets this attack succeeds against take 2d20+10 physical damage and are knocked back to Far range. Targets who mark HP from this attack become [Vulnerable](../../../core-mechanics/conditions.md#vulnerable) until they clear a HP. Targets this attack failed against must mark a Stress.
- **Fearsome - Reaction:** When Mitera makes a successful attack roll against a PC or a PC fails a roll within Far range, you gain a Fear.
- **Seven-Headed - Reaction:** When Mitera takes damage, roll a d8. Permanently remove the “Elemental Breath” option that corresponds to the result. On a result of 8, or if the corresponding option has already been removed, tick down the Diamond Hide countdown (see “Diamond Hide”).
