---
type: Adversary
title: "Gargoyle"
description: "A magically animated statue resembling a terrifying beast or demon."
tags: [adversary, tier-2, bruiser]
status: stable
generated: { by: antigravity/gemini, at: "2026-12-26T15:35:00Z" }
sources:
  - id: dh-srd-2.0
    resource: "Daggerheart System Reference Document 2.0 (2026-08-25), p. 121"
    title: Daggerheart System Reference Document 2.0
    author: "team:darrington-press"
    last_modified: "2026-08-25T00:00:00Z"
x-dh-tier: 2
x-dh-adversary-type: "Bruiser"
x-dh-difficulty: 13
x-dh-thresholds: { major: 14, severe: 28 }
x-dh-hp: 8
x-dh-stress: 2
x-dh-attack-modifier: "+2"
x-dh-standard-attack: { name: "Stone Claws", range: "Melee", damage: "2d10+3 phy" }
x-dh-experiences: ["Camouflage +4", "Ruins +3"]
x-dh-features:
  - { name: "Unliving", type: "Passive" }
  - { name: "Swooping Strike", type: "Action" }
  - { name: "Petrifying Slash", type: "Reaction" }
---

# Gargoyle

**Tier 2 Bruiser**

A magically animated statue resembling a terrifying beast or demon.

**Motives & Tactics:** Hide in plain sight, overwatch, swoop down

| Difficulty | Thresholds | HP | Stress |
| :--- | :--- | :--- | :--- |
| 13 | 14/28 | 8 | 2 |

- **ATK:** +2
- **Stone Claws:** Melee | 2d10+3 phy
- **Experience:** Camouflage +4, Ruins +3

## Features

- **Unliving - Passive:** The Gargoyle has resistance to magic damage.
- **Swooping Strike - Action:** Choose a point within Far range. The Gargoyle moves to that point and makes a standard attack against one target along its path.
- **Petrifying Slash - Reaction:** When the Gargoyle deals damage, the target must succeed on a Strength Reaction Roll or become [Vulnerable](../../../core-mechanics/conditions.md#vulnerable). If the target is already [Vulnerable](../../../core-mechanics/conditions.md#vulnerable), they become [Restrained](../../../core-mechanics/conditions.md#restrained). If the target is already [Vulnerable](../../../core-mechanics/conditions.md#vulnerable) and [Restrained](../../../core-mechanics/conditions.md#restrained), they must make a death move. The PC can spend a Hope per condition to clear it.
