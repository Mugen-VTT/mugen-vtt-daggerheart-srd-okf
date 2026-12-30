---
type: Adversary
title: "Patchwork Zombie Hulk"
description: "A towering gestalt of corpses moving as one, with torso-sized limbs and fists as large as a grown halfling."
tags: [adversary, tier-1, solo]
status: stable
generated: { by: antigravity/gemini, at: "2026-12-26T15:35:00Z" }
sources:
  - id: dh-srd-2.0
    resource: "Daggerheart System Reference Document 2.0 (2026-08-25), p. 113"
    title: Daggerheart System Reference Document 2.0
    author: "team:darrington-press"
    last_modified: "2026-08-25T00:00:00Z"
x-dh-tier: 1
x-dh-adversary-type: "Solo"
x-dh-difficulty: 13
x-dh-thresholds: { major: 8, severe: 15 }
x-dh-hp: 10
x-dh-stress: 3
x-dh-attack-modifier: "+4"
x-dh-standard-attack: { name: "Too Many Arms", range: "Very Close", damage: "1d20 phy" }
x-dh-experiences: ["Intimidation +2", "Tear Things Apart +2"]
x-dh-features:
  - { name: "Destructible", type: "Passive" }
  - { name: "Flailing Limbs", type: "Passive" }
  - { name: "Another for the Pile", type: "Action" }
  - { name: "Tormented Screams", type: "Action" }
---

# Patchwork Zombie Hulk

**Tier 1 Solo**

A towering gestalt of corpses moving as one, with torso-sized limbs and fists as large as a grown halfling.

**Motives & Tactics:** Absorb corpses, flail, hunger, terrify

| Difficulty | Thresholds | HP | Stress |
| :--- | :--- | :--- | :--- |
| 13 | 8/15 | 10 | 3 |

- **ATK:** +4
- **Too Many Arms:** Very Close | 1d20 phy
- **Experience:** Intimidation +2, Tear Things Apart +2

## Features

- **Destructible - Passive:** When the Zombie takes Major or greater damage, they mark an additional HP.
- **Flailing Limbs - Passive:** When the Zombie makes a standard attack, they can attack all targets within Very Close range.
- **Another for the Pile - Action:** When the Zombie is within Very Close range of a corpse, they can incorporate it into themselves, clearing a HP and a Stress.
- **Tormented Screams - Action:** Mark a Stress to cause all PCs within Far range to make a Presence Reaction Roll (13). Targets who fail lose a Hope and you gain a Fear for each. Targets who succeed must mark a Stress.
