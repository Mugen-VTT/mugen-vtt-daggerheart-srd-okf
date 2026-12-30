---
type: Adversary
title: "Mechanorb"
description: "A floating clockwork sphere that has telescoping limbs and comes from a realm of machines and metal."
tags: [adversary, tier-1, standard]
status: stable
generated: { by: antigravity/gemini, at: "2026-12-26T15:35:00Z" }
sources:
  - id: dh-srd-2.0
    resource: "Daggerheart System Reference Document 2.0 (2026-08-25), p. 104"
    title: Daggerheart System Reference Document 2.0
    author: "team:darrington-press"
    last_modified: "2026-08-25T00:00:00Z"
x-dh-tier: 1
x-dh-adversary-type: "Standard"
x-dh-difficulty: 12
x-dh-thresholds: { major: 5, severe: 10 }
x-dh-hp: 4
x-dh-stress: 3
x-dh-attack-modifier: "+1"
x-dh-standard-attack: { name: "Needle", range: "Melee", damage: "1d10+1 phy" }
x-dh-experiences: ["Machines +2"]
x-dh-features:
  - { name: "Hive Mind", type: "Passive" }
  - { name: "Adaptive Tactics", type: "Passive" }
---

# Mechanorb

**Tier 1 Standard**

A floating clockwork sphere that has telescoping limbs and comes from a realm of machines and metal.

**Motives & Tactics:** Coordinate, (dis)assemble, move orthogonally, speak in binary

| Difficulty | Thresholds | HP | Stress |
| :--- | :--- | :--- | :--- |
| 12 | 5/10 | 4 | 3 |

- **ATK:** +1
- **Needle:** Melee | 1d10+1 phy
- **Experience:** Machines +2

## Features

- **Hive Mind - Passive:** The Mechanorb gains a +1 bonus to their Difficulty for each other Mechanorb within Close range.
- **Adaptive Tactics - Passive:** Pool. When the Mechanorb fails an attack roll, add a token to the Mechanorb Pool. All Mechanorbs in the scene gain a bonus to attack rolls equal to the number of tokens in the Mechanorb Pool. Clear all tokens when any Mechanorb takes Severe damage or is defeated.
