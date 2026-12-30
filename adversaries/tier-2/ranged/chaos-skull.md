---
type: Adversary
title: "Chaos Skull"
description: "A floating humanoid skull animated by scintillating magic."
tags: [adversary, tier-2, ranged]
status: stable
generated: { by: antigravity/gemini, at: "2026-12-26T15:35:00Z" }
sources:
  - id: dh-srd-2.0
    resource: "Daggerheart System Reference Document 2.0 (2026-08-25), p. 116"
    title: Daggerheart System Reference Document 2.0
    author: "team:darrington-press"
    last_modified: "2026-08-25T00:00:00Z"
x-dh-tier: 2
x-dh-adversary-type: "Ranged"
x-dh-difficulty: 15
x-dh-thresholds: { major: 8, severe: 16 }
x-dh-hp: 5
x-dh-stress: 4
x-dh-attack-modifier: "+2"
x-dh-standard-attack: { name: "Energy Blast", range: "Close", damage: "2d8+3 mag" }
x-dh-features:
  - { name: "Levitation", type: "Passive" }
  - { name: "Wards", type: "Passive" }
  - { name: "Magic Burst", type: "Action" }
  - { name: "Siphon Magic", type: "Action" }
---

# Chaos Skull

**Tier 2 Ranged**

A floating humanoid skull animated by scintillating magic.

**Motives & Tactics:** Cackle, consume magic, serve creator

| Difficulty | Thresholds | HP | Stress |
| :--- | :--- | :--- | :--- |
| 15 | 8/16 | 5 | 4 |

- **ATK:** +2
- **Energy Blast:** Close | 2d8+3 mag

## Features

- **Levitation - Passive:** The Skull levitates several feet off the ground and can’t be [Restrained](../../../core-mechanics/conditions.md#restrained).
- **Wards - Passive:** The Skull is resistant to magic damage.
- **Magic Burst - Action:** Mark a Stress to make an attack against all targets within Close range. Targets the Skull succeeds against take 2d6+4 magic damage.
- **Siphon Magic - Action:** Spend a Fear to make an attack against a PC with a Spellcast trait within Very Close range. On a success, the target marks 1d4 Stress and the Skull clears that many Stress. Additionally, on a success, the Skull can immediately be spotlighted again.
