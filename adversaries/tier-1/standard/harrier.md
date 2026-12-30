---
type: Adversary
title: "Harrier"
description: "A nimble fighter armed with javelins."
tags: [adversary, tier-1, standard]
status: stable
generated: { by: antigravity/gemini, at: "2026-12-26T15:35:00Z" }
sources:
  - id: dh-srd-2.0
    resource: "Daggerheart System Reference Document 2.0 (2026-08-25), p. 102"
    title: Daggerheart System Reference Document 2.0
    author: "team:darrington-press"
    last_modified: "2026-08-25T00:00:00Z"
x-dh-tier: 1
x-dh-adversary-type: "Standard"
x-dh-difficulty: 12
x-dh-thresholds: { major: 5, severe: 9 }
x-dh-hp: 3
x-dh-stress: 3
x-dh-attack-modifier: "+1"
x-dh-standard-attack: { name: "Javelin", range: "Close", damage: "1d6+2 phy" }
x-dh-experiences: ["Camouflage +2"]
x-dh-features:
  - { name: "Maintain Distance", type: "Passive" }
  - { name: "Fall Back", type: "Reaction" }
---

# Harrier

**Tier 1 Standard**

A nimble fighter armed with javelins.

**Motives & Tactics:** Flank, harry, kite, profit

| Difficulty | Thresholds | HP | Stress |
| :--- | :--- | :--- | :--- |
| 12 | 5/9 | 3 | 3 |

- **ATK:** +1
- **Javelin:** Close | 1d6+2 phy
- **Experience:** Camouflage +2

## Features

- **Maintain Distance - Passive:** After making a standard attack, the Harrier can move anywhere within Far range.
- **Fall Back - Reaction:** When a creature moves into Melee range to make an attack, you can mark a Stress before the attack roll to move anywhere within Close range and make an attack against that creature. On a success, deal 1d10+2 physical damage.
