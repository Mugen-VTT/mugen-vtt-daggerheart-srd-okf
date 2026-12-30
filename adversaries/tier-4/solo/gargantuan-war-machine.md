---
type: Adversary
title: "Gargantuan War Machine"
description: "A 100-foot-tall adamantine construct that has gemstone eyes, powered by a chest crucible of elemental flame."
tags: [adversary, tier-4, solo]
status: stable
generated: { by: antigravity/gemini, at: "2026-12-26T15:35:00Z" }
sources:
  - id: dh-srd-2.0
    resource: "Daggerheart System Reference Document 2.0 (2026-08-25), p. 150"
    title: Daggerheart System Reference Document 2.0
    author: "team:darrington-press"
    last_modified: "2026-08-25T00:00:00Z"
x-dh-tier: 4
x-dh-adversary-type: "Solo"
x-dh-difficulty: 20
x-dh-thresholds: { major: 48, severe: 88 }
x-dh-hp: 10
x-dh-stress: 6
x-dh-attack-modifier: "+7"
x-dh-standard-attack: { name: "Fists of Iron", range: "Close", damage: "4d12+10 phy" }
x-dh-experiences: ["Unbreakable +3"]
x-dh-features:
  - { name: "Relentless (3)", type: "Passive" }
  - { name: "Awesome Size", type: "Passive" }
  - { name: "Rocket Punch", type: "Action" }
  - { name: "Ground-Breaking Stomp", type: "Action" }
  - { name: "Supercharged", type: "Reaction" }
---

# Gargantuan War Machine

**Tier 4 Solo**

A 100-foot-tall adamantine construct that has gemstone eyes, powered by a chest crucible of elemental flame.

**Motives & Tactics:** Crush, destroy

| Difficulty | Thresholds | HP | Stress |
| :--- | :--- | :--- | :--- |
| 20 | 48/88 | 10 | 6 |

- **ATK:** +7
- **Fists of Iron:** Close | 4d12+10 phy
- **Experience:** Unbreakable +3

## Features

- **Relentless (3) - Passive:** The Machine can be spotlighted up to three times per GM turn. Spend Fear as usual to spotlight it.
- **Awesome Size - Passive:** When the Machine enters the battlefield, each PC must either lose a Hope or mark 1d4 Stress.
- **Rocket Punch - Action:** Mark a Stress to make an attack against a PC within Close range. On a success, the target takes 4d12+10 direct physical damage and marks 2 Armor Slots without gaining their benefits.
- **Ground-Breaking Stomp - Action:** Spend a Fear to choose a point within Close range and make an attack roll against all enemies within Close range of that point. Targets the attack succeeds against take 4d12 direct physical damage and are [Vulnerable](../../../core-mechanics/conditions.md#vulnerable) until they are spotlighted. Additionally, the entire area becomes rubble, and a PC must succeed on an Agility Reaction Roll (16) to move through it.
- **Supercharged - Reaction:** Countdown (Loop 2d6). When the Machine is spotlighted for the first time, activate the countdown. It ticks down each time the Machine is spotlighted. When it triggers, place a token on this stat block as the Machine’s chest crucible flares with magical flame. For each token on this stat block, the Machine gains a +1 bonus to Difficulty and attack rolls, and its standard attack deals an extra 1d12 damage. Remove a token when the Machine takes Severe damage.
