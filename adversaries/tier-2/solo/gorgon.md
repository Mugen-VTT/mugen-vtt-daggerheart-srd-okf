---
type: Adversary
title: "Gorgon"
description: "A snake-headed, scaled humanoid with a gilded bow, enraged that their peace has been disturbed."
tags: [adversary, tier-2, solo]
status: stable
generated: { by: antigravity/gemini, at: "2026-12-26T15:35:00Z" }
sources:
  - id: dh-srd-2.0
    resource: "Daggerheart System Reference Document 2.0 (2026-08-25), p. 123"
    title: Daggerheart System Reference Document 2.0
    author: "team:darrington-press"
    last_modified: "2026-08-25T00:00:00Z"
x-dh-tier: 2
x-dh-adversary-type: "Solo"
x-dh-difficulty: 15
x-dh-thresholds: { major: 13, severe: 25 }
x-dh-hp: 9
x-dh-stress: 3
x-dh-attack-modifier: "+4"
x-dh-standard-attack: { name: "Sunsear Shortbow", range: "Far", damage: "2d20+3 mag" }
x-dh-experiences: ["Stealth +3"]
x-dh-features:
  - { name: "Relentless (2)", type: "Passive" }
  - { name: "Sunsear Arrows", type: "Passive" }
  - { name: "Crown of Serpents", type: "Action" }
  - { name: "Petrifying Gaze", type: "Reaction" }
  - { name: "Momentum", type: "Reaction" }
---

# Gorgon

**Tier 2 Solo**

A snake-headed, scaled humanoid with a gilded bow, enraged that their peace has been disturbed.

**Motives & Tactics:** Corner, hit-and-run, petrify, seek vengeance

| Difficulty | Thresholds | HP | Stress |
| :--- | :--- | :--- | :--- |
| 15 | 13/25 | 9 | 3 |

- **ATK:** +4
- **Sunsear Shortbow:** Far | 2d20+3 mag
- **Experience:** Stealth +3

## Features

- **Relentless (2) - Passive:** The Gorgon can be spotlighted up to two times per GM turn. Spend Fear as usual to spotlight them.
- **Sunsear Arrows - Passive:** When the Gorgon makes a successful standard attack, the target Glows until the end of the scene and can’t become [Hidden](../../../core-mechanics/conditions.md#hidden). Attack rolls made against a Glowing target have advantage.
- **Crown of Serpents - Action:** Make an attack roll against a target within Melee range using the Gorgon’s protective snakes. On a success, mark a Stress to deal 2d10+4 physical damage and the target must mark a Stress.
- **Petrifying Gaze - Reaction:** When the Gorgon takes damage from an attack within Close range, you can spend a Fear to force the attacker to make an Instinct Reaction Roll. On a failure, they begin to turn to stone, marking a HP and starting a Petrification Countdown (4). This countdown ticks down when the Gorgon is attacked. When it triggers, the target must make a death move. If the Gorgon is defeated, all petrification countdowns end.
- **Momentum - Reaction:** When the Gorgon makes a successful attack against a PC, you gain a Fear.
