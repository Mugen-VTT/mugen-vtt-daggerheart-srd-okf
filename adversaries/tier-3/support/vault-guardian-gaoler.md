---
type: Adversary
title: "Vault Guardian Gaoler"
description: "A boxy, dust-covered construct with thick metallic swinging doors on their torso."
tags: [adversary, tier-3, support]
status: stable
generated: { by: antigravity/gemini, at: "2026-12-26T15:35:00Z" }
sources:
  - id: dh-srd-2.0
    resource: "Daggerheart System Reference Document 2.0 (2026-08-25), p. 142"
    title: Daggerheart System Reference Document 2.0
    author: "team:darrington-press"
    last_modified: "2026-08-25T00:00:00Z"
x-dh-tier: 3
x-dh-adversary-type: "Support"
x-dh-difficulty: 16
x-dh-thresholds: { major: 19, severe: 33 }
x-dh-hp: 5
x-dh-stress: 3
x-dh-attack-modifier: "+2"
x-dh-standard-attack: { name: "Body Bash", range: "Very Close", damage: "3d6+2 phy" }
x-dh-features:
  - { name: "Blocking Shield", type: "Passive" }
  - { name: "Lock Up", type: "Action" }
---

# Vault Guardian Gaoler

**Tier 3 Support**

A boxy, dust-covered construct with thick metallic swinging doors on their torso.

**Motives & Tactics:** Carry away, entrap, protect, pummel

| Difficulty | Thresholds | HP | Stress |
| :--- | :--- | :--- | :--- |
| 16 | 19/33 | 5 | 3 |

- **ATK:** +2
- **Body Bash:** Very Close | 3d6+2 phy

## Features

- **Blocking Shield - Passive:** Creatures within Melee range of the Gaoler have disadvantage on attack rolls against them. Creatures trapped inside the Gaoler are immune to this feature.
- **Lock Up - Action:** Mark a Stress to make an attack against a target within Very Close range. On a success, the target is [Restrained](../../../core-mechanics/conditions.md#restrained) within the Gaoler until freed with a successful Strength Roll (18). While [Restrained](../../../core-mechanics/conditions.md#restrained), the target can only attack the Gaoler.
