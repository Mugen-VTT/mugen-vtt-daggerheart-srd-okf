---
type: Adversary
title: "Waxwork Creation"
description: "A ten-foot-tall, semisolid (and semisentient) candle wax construct."
tags: [adversary, tier-1, solo]
status: stable
generated: { by: antigravity/gemini, at: "2026-12-26T15:35:00Z" }
sources:
  - id: dh-srd-2.0
    resource: "Daggerheart System Reference Document 2.0 (2026-08-25), p. 111"
    title: Daggerheart System Reference Document 2.0
    author: "team:darrington-press"
    last_modified: "2026-08-25T00:00:00Z"
x-dh-tier: 1
x-dh-adversary-type: "Solo"
x-dh-difficulty: 13
x-dh-thresholds: { major: 8, severe: 15 }
x-dh-hp: 10
x-dh-stress: 3
x-dh-attack-modifier: "+2"
x-dh-standard-attack: { name: "Fists", range: "Very Close", damage: "1d20 phy" }
x-dh-experiences: ["Giant-Sized +2"]
x-dh-features:
  - { name: "Relentless (2)", type: "Passive" }
  - { name: "No Vital Organs", type: "Passive" }
  - { name: "Wax Ball", type: "Action" }
  - { name: "Splutch!", type: "Reaction" }
  - { name: "Smothering Grapple", type: "Reaction" }
---

# Waxwork Creation

**Tier 1 Solo**

A ten-foot-tall, semisolid (and semisentient) candle wax construct.

**Motives & Tactics:** Lumber menacingly, moan with the pain of unlife, smother

| Difficulty | Thresholds | HP | Stress |
| :--- | :--- | :--- | :--- |
| 13 | 8/15 | 10 | 3 |

- **ATK:** +2
- **Fists:** Very Close | 1d20 phy
- **Experience:** Giant-Sized +2

## Features

- **Relentless (2) - Passive:** The Creation can be spotlighted up to two times per GM turn. Spend Fear as usual to spotlight it.
- **No Vital Organs - Passive:** The Creation doesn’t take extra damage from attacks that critically succeed against it.
- **Wax Ball - Action:** Mark a Stress to have the Creation throw a ball of wax at a target within Far range. Make an attack against the target. On a success, the target takes 1d12+2 physical damage and becomes [Restrained](../../../core-mechanics/conditions.md#restrained) until they succeed on a Strength Roll (15).
- **Splutch! - Reaction:** When a PC within Melee range of the Creation makes a weapon attack against it, roll a d6. On a 5 or higher, the attacker’s weapon gets stuck in the Creation and can be removed only with a successful Strength Roll (15).
- **Smothering Grapple - Reaction:** When the Creation makes a successful standard attack against a target within Melee range, you can spend a Fear to Trap the target inside the Creation’s wax body. While Trapped, the target is [Restrained](../../../core-mechanics/conditions.md#restrained) and must mark a Stress and move with the Creation each time it’s spotlighted. A Trapped creature is freed when the Creation takes Major or greater damage.
