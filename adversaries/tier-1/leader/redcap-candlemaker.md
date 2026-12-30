---
type: Adversary
title: "Redcap Candlemaker"
description: "A pale, gaunt cult leader wearing a conical red cap sealed on their head with candle wax. They wield a long rod with a candle atop it made from a hanged criminal’s hand."
tags: [adversary, tier-1, leader]
status: stable
generated: { by: antigravity/gemini, at: "2026-12-26T15:35:00Z" }
sources:
  - id: dh-srd-2.0
    resource: "Daggerheart System Reference Document 2.0 (2026-08-25), p. 108"
    title: Daggerheart System Reference Document 2.0
    author: "team:darrington-press"
    last_modified: "2026-08-25T00:00:00Z"
x-dh-tier: 1
x-dh-adversary-type: "Leader"
x-dh-difficulty: 13
x-dh-thresholds: { major: 7, severe: 13 }
x-dh-hp: 6
x-dh-stress: 3
x-dh-attack-modifier: "+3"
x-dh-standard-attack: { name: "Burning Candlestick", range: "Very Close", damage: "1d10+2 mag" }
x-dh-experiences: ["Vigilance +3"]
x-dh-features:
  - { name: "Hand of Glory", type: "Passive" }
  - { name: "Torchbearer", type: "Passive" }
  - { name: "Dance in the Flames", type: "Action" }
---

# Redcap Candlemaker

**Tier 1 Leader**

A pale, gaunt cult leader wearing a conical red cap sealed on their head with candle wax. They wield a long rod with a candle atop it made from a hanged criminal’s hand.

**Motives & Tactics:** Cast long shadows, keep out of the fray, show them the light

| Difficulty | Thresholds | HP | Stress |
| :--- | :--- | :--- | :--- |
| 13 | 7/13 | 6 | 3 |

- **ATK:** +3
- **Burning Candlestick:** Very Close | 1d10+2 mag
- **Experience:** Vigilance +3

## Features

- **Hand of Glory - Passive:** When the Candlemaker appears, place 5 tokens on this stat block. Remove a token whenever the Candlemaker marks a HP. While this stat block has 1 or more tokens on it, the Candlemaker is [Hidden](../../../core-mechanics/conditions.md#hidden).
- **Torchbearer - Passive:** The light of the Candlemaker’s Hand of Glory inspires bloodlust in their allies. While this stat block has 1 or more tokens on it, each Redcap adversary within Close range gains a +1 bonus to their damage rolls.
- **Dance in the Flames - Action:** Spend a token from this stat block. The Candlemaker conjures a ball of fire on a group of PCs within Far range. Each target must make an Agility Reaction Roll. Targets who fail take 2d10 magic damage. Targets who succeed take half damage.
