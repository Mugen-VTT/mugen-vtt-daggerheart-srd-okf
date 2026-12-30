---
type: Adversary
title: "Mountain Troll"
description: "A hideous giant born out of a massive rock. They wear purloined armor and a belt of severed heads or skulls."
tags: [adversary, tier-1, solo]
status: stable
generated: { by: antigravity/gemini, at: "2026-12-26T15:35:00Z" }
sources:
  - id: dh-srd-2.0
    resource: "Daggerheart System Reference Document 2.0 (2026-08-25), p. 105"
    title: Daggerheart System Reference Document 2.0
    author: "team:darrington-press"
    last_modified: "2026-08-25T00:00:00Z"
x-dh-tier: 1
x-dh-adversary-type: "Solo"
x-dh-difficulty: 14
x-dh-thresholds: { major: 8, severe: 15 }
x-dh-hp: 8
x-dh-stress: 3
x-dh-attack-modifier: "+2"
x-dh-standard-attack: { name: "Skull Flail", range: "Very Close", damage: "1d8+1 phy" }
x-dh-experiences: ["Mountains +4"]
x-dh-features:
  - { name: "Relentless (3)", type: "Passive" }
  - { name: "Stolen Armor", type: "Passive" }
  - { name: "Flail Swipe", type: "Action" }
  - { name: "Double Swipe", type: "Action" }
---

# Mountain Troll

**Tier 1 Solo**

A hideous giant born out of a massive rock. They wear purloined armor and a belt of severed heads or skulls.

**Motives & Tactics:** Ambush, bellow, hurl large boulders, smash, stomp

| Difficulty | Thresholds | HP | Stress |
| :--- | :--- | :--- | :--- |
| 14 | 8/15 | 8 | 3 |

- **ATK:** +2
- **Skull Flail:** Very Close | 1d8+1 phy
- **Experience:** Mountains +4

## Features

- **Relentless (3) - Passive:** The Troll can be spotlighted up to three times per GM turn. Spend Fear as usual to spotlight them.
- **Stolen Armor - Passive:** Countdown. When combat begins, activate a countdown with a value equal to the number of PCs. When the Troll takes damage, reduce the severity by one threshold, then tick down the countdown. When it triggers, the Troll evolves (see “Enraged Mountain Troll”).
- **Flail Swipe - Action:** Mark a Stress to make an attack against all targets in front of the Troll within Very Close range. Targets the Troll succeeds against take 2d8+2 physical damage. Enraged Mountain Troll - Evolution: The Troll loses their “Stolen Armor” and “Flail Swipe” features, then gains a +1 bonus to their Difficulty. Additionally, they gain the “Double Swipe” feature and replace “Skull Flail” with the following standard attack: Claw Swipe: Very Close | 1d10+3 phy
- **Double Swipe - Action:** Spend a Fear to move up to Close range and make two standard attacks against a target within Melee range. If both attacks succeed, combine the damage, and the target loses a Hope.
