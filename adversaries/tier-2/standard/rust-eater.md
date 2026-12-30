---
type: Adversary
title: "Rust Eater"
description: "A pony-sized cockroach coated in a corrosive chitin that turns metal into rust."
tags: [adversary, tier-2, standard]
status: stable
generated: { by: antigravity/gemini, at: "2026-12-26T15:35:00Z" }
sources:
  - id: dh-srd-2.0
    resource: "Daggerheart System Reference Document 2.0 (2026-08-25), p. 127"
    title: Daggerheart System Reference Document 2.0
    author: "team:darrington-press"
    last_modified: "2026-08-25T00:00:00Z"
x-dh-tier: 2
x-dh-adversary-type: "Standard"
x-dh-difficulty: 12
x-dh-thresholds: { major: 10, severe: 18 }
x-dh-hp: 5
x-dh-stress: 2
x-dh-attack-modifier: "+1"
x-dh-standard-attack: { name: "Bite", range: "Melee", damage: "2d6+4 phy" }
x-dh-experiences: ["Snuffle +3"]
x-dh-features:
  - { name: "Stifling Pheromones", type: "Passive" }
  - { name: "Rust Touch", type: "Passive" }
---

# Rust Eater

**Tier 2 Standard**

A pony-sized cockroach coated in a corrosive chitin that turns metal into rust.

**Motives & Tactics:** Avoid detection, eat rust, sniff out metal

| Difficulty | Thresholds | HP | Stress |
| :--- | :--- | :--- | :--- |
| 12 | 10/18 | 5 | 2 |

- **ATK:** +1
- **Bite:** Melee | 2d6+4 phy
- **Experience:** Snuffle +3

## Features

- **Stifling Pheromones - Passive:** A PC who makes an action roll within Very Close range of the Rust Eater must succeed on an Instinct Reaction Roll or mark a Stress.
- **Rust Touch - Passive:** The Rust Eater’s carapace is coated in a corrosive acid that pits and rusts metal. When a PC within Melee range of the Rust Easter succeeds on an attack against it with a metal weapon, reduce the weapon’s damage die by one step (for example, d8 to d6 or d6 to d4). If a weapon’s damage die is reduced below a d4, the weapon crumbles into rust. The Rust Eater then devours the rust pile and clears a HP.
