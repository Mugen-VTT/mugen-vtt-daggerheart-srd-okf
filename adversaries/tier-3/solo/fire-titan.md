---
type: Adversary
title: "Fire Titan"
description: "An armor-clad goliath who has ash-gray skin and fiery hair and wields a masterwork greatsword crafted in their own smithy."
tags: [adversary, tier-3, solo]
status: stable
generated: { by: antigravity/gemini, at: "2026-12-26T15:35:00Z" }
sources:
  - id: dh-srd-2.0
    resource: "Daggerheart System Reference Document 2.0 (2026-08-25), p. 135"
    title: Daggerheart System Reference Document 2.0
    author: "team:darrington-press"
    last_modified: "2026-08-25T00:00:00Z"
x-dh-tier: 3
x-dh-adversary-type: "Solo"
x-dh-difficulty: 18
x-dh-thresholds: { major: 19, severe: 35 }
x-dh-hp: 10
x-dh-stress: 5
x-dh-attack-modifier: "+3"
x-dh-standard-attack: { name: "Greatsword", range: "Close", damage: "3d12+4 phy" }
x-dh-experiences: ["Smithing +5", "Tactics +3"]
x-dh-features:
  - { name: "Relentless (3)", type: "Passive" }
  - { name: "Masterwork Armor", type: "Passive" }
  - { name: "Momentum", type: "Passive" }
  - { name: "Hurl Rock", type: "Action" }
  - { name: "Skull Splitter", type: "Action" }
  - { name: "Blazing Heart", type: "Reaction" }
---

# Fire Titan

**Tier 3 Solo**

An armor-clad goliath who has ash-gray skin and fiery hair and wields a masterwork greatsword crafted in their own smithy.

**Motives & Tactics:** Act valorously, make war, think tactically

| Difficulty | Thresholds | HP | Stress |
| :--- | :--- | :--- | :--- |
| 18 | 19/35 | 10 | 5 |

- **ATK:** +3
- **Greatsword:** Close | 3d12+4 phy
- **Experience:** Smithing +5, Tactics +3

## Features

- **Relentless (3) - Passive:** The Titan can be spotlighted up to three times per GM turn. Spend Fear as usual to spotlight them.
- **Masterwork Armor - Passive:** Countdown (3). When the Titan first appears, activate the countdown. It ticks down when the Titan takes Major or Severe damage. Until the countdown triggers, reduce incoming damage by 1d12. When it triggers, the Titan gains a +1 bonus to their Difficulty and attack rolls.
- **Momentum - Passive:** When the Titan makes a successful attack against a PC, you gain a Fear.
- **Hurl Rock - Action:** Mark a Stress to choose a point within Far range, then make an attack against all targets between the Titan and that point. Targets the Titan succeeds against take 3d12 physical damage.
- **Skull Splitter - Action:** Mark a Stress to place a token on this stat block. The next time the Titan is spotlighted, you must spend the token from this stat block and make an attack against a PC within Close range. On a success, deal 3d20+5 direct physical damage. On a failure, the target marks a Stress.
- **Blazing Heart - Reaction:** When the Titan marks half or more of their HP, you can spend a Fear and mark any number of Stress to clear a number of HP equal to the number of Stress marked.
