---
type: Adversary
title: "Head Guard"
description: "A seasoned guard with a mace, a whistle, and a bellowing voice."
tags: [adversary, tier-1, leader]
status: stable
generated: { by: antigravity/gemini, at: "2026-12-26T15:35:00Z" }
sources:
  - id: dh-srd-2.0
    resource: "Daggerheart System Reference Document 2.0 (2026-08-25), p. 101"
    title: Daggerheart System Reference Document 2.0
    author: "team:darrington-press"
    last_modified: "2026-08-25T00:00:00Z"
x-dh-tier: 1
x-dh-adversary-type: "Leader"
x-dh-difficulty: 15
x-dh-thresholds: { major: 7, severe: 13 }
x-dh-hp: 7
x-dh-stress: 3
x-dh-attack-modifier: "+4"
x-dh-standard-attack: { name: "Mace", range: "Melee", damage: "1d10+4 phy" }
x-dh-experiences: ["Commander +2", "Local Knowledge +2"]
x-dh-features:
  - { name: "Rally Guards", type: "Action" }
  - { name: "On My Signal", type: "Reaction" }
  - { name: "Momentum", type: "Reaction" }
---

# Head Guard

**Tier 1 Leader**

A seasoned guard with a mace, a whistle, and a bellowing voice.

**Motives & Tactics:** Arrest, close gates, pin down, seek glory

| Difficulty | Thresholds | HP | Stress |
| :--- | :--- | :--- | :--- |
| 15 | 7/13 | 7 | 3 |

- **ATK:** +4
- **Mace:** Melee | 1d10+4 phy
- **Experience:** Commander +2, Local Knowledge +2

## Features

- **Rally Guards - Action:** Spend 2 Fear to spotlight the Head Guard and up to 2d4 allies within Far range.
- **On My Signal - Reaction:** Countdown (5). When the Head Guard is in the spotlight for the first time, activate the countdown. It ticks down when a PC makes an attack roll. When it triggers, all Archer Guards within Far range make a standard attack with advantage against the nearest target within their range. If any attacks succeed on the same target, combine their damage.
- **Momentum - Reaction:** When the Head Guard makes a successful attack against a PC, you gain a Fear.
