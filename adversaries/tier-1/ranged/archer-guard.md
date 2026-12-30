---
type: Adversary
title: "Archer Guard"
description: "A tall guard bearing a longbow and quiver with arrows fletched in the settlement’s colors."
tags: [adversary, tier-1, ranged]
status: stable
generated: { by: antigravity/gemini, at: "2026-12-26T15:35:00Z" }
sources:
  - id: dh-srd-2.0
    resource: "Daggerheart System Reference Document 2.0 (2026-08-25), p. 101"
    title: Daggerheart System Reference Document 2.0
    author: "team:darrington-press"
    last_modified: "2026-08-25T00:00:00Z"
x-dh-tier: 1
x-dh-adversary-type: "Ranged"
x-dh-difficulty: 10
x-dh-thresholds: { major: 4, severe: 8 }
x-dh-hp: 3
x-dh-stress: 2
x-dh-attack-modifier: "+1"
x-dh-standard-attack: { name: "Longbow", range: "Far", damage: "1d8+3 phy" }
x-dh-experiences: ["Local Knowledge +3"]
x-dh-features:
  - { name: "Hobbling Shot", type: "Action" }
---

# Archer Guard

**Tier 1 Ranged**

A tall guard bearing a longbow and quiver with arrows fletched in the settlement’s colors.

**Motives & Tactics:** Arrest, close gates, make it through the day, pin down

| Difficulty | Thresholds | HP | Stress |
| :--- | :--- | :--- | :--- |
| 10 | 4/8 | 3 | 2 |

- **ATK:** +1
- **Longbow:** Far | 1d8+3 phy
- **Experience:** Local Knowledge +3

## Features

- **Hobbling Shot - Action:** Make an attack against a target within Far range. On a success, mark a Stress to deal 1d12+3 physical damage. If the target marks HP from this attack, they have disadvantage on Agility Rolls until they clear at least 1 HP.
