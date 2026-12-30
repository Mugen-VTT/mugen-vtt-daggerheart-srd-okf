---
type: Adversary
title: "Master Assassin"
description: "A seasoned killer with a threatening voice and a deadly blade."
tags: [adversary, tier-2, leader]
status: stable
generated: { by: antigravity/gemini, at: "2026-12-26T15:35:00Z" }
sources:
  - id: dh-srd-2.0
    resource: "Daggerheart System Reference Document 2.0 (2026-08-25), p. 114"
    title: Daggerheart System Reference Document 2.0
    author: "team:darrington-press"
    last_modified: "2026-08-25T00:00:00Z"
x-dh-tier: 2
x-dh-adversary-type: "Leader"
x-dh-difficulty: 15
x-dh-thresholds: { major: 12, severe: 25 }
x-dh-hp: 7
x-dh-stress: 5
x-dh-attack-modifier: "+5"
x-dh-standard-attack: { name: "Serrated Dagger", range: "Close", damage: "2d10+2 phy" }
x-dh-experiences: ["Command +3", "Intrusion +3"]
x-dh-features:
  - { name: "Won’t See It Coming", type: "Passive" }
  - { name: "Strike as One", type: "Action" }
  - { name: "The Subtle Blade", type: "Reaction" }
  - { name: "Momentum", type: "Reaction" }
---

# Master Assassin

**Tier 2 Leader**

A seasoned killer with a threatening voice and a deadly blade.

**Motives & Tactics:** Ambush, get out alive, kill, prepare for all scenarios

| Difficulty | Thresholds | HP | Stress |
| :--- | :--- | :--- | :--- |
| 15 | 12/25 | 7 | 5 |

- **ATK:** +5
- **Serrated Dagger:** Close | 2d10+2 phy
- **Experience:** Command +3, Intrusion +3

## Features

- **Won’t See It Coming - Passive:** The Assassin deals direct damage while they’re [Hidden](../../../core-mechanics/conditions.md#hidden).
- **Strike as One - Action:** Mark a Stress to spotlight a number of other Assassins equal to the Assassin’s unmarked Stress.
- **The Subtle Blade - Reaction:** When the Assassin successfully makes a standard attack against a [Vulnerable](../../../core-mechanics/conditions.md#vulnerable) target, you can spend a Fear to deal Severe damage instead of their standard damage.
- **Momentum - Reaction:** When the Assassin makes a successful attack against a PC, you gain a Fear.
