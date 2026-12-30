---
type: Adversary
title: "Ravenous Mockery"
description: "A shapeshifting predator that assumes the appearance of inanimate objects to lure unwary prey into its threat range."
tags: [adversary, tier-2, standard]
status: stable
generated: { by: antigravity/gemini, at: "2026-12-26T15:35:00Z" }
sources:
  - id: dh-srd-2.0
    resource: "Daggerheart System Reference Document 2.0 (2026-08-25), p. 126"
    title: Daggerheart System Reference Document 2.0
    author: "team:darrington-press"
    last_modified: "2026-08-25T00:00:00Z"
x-dh-tier: 2
x-dh-adversary-type: "Standard"
x-dh-difficulty: 14
x-dh-thresholds: { major: 8, severe: 19 }
x-dh-hp: 4
x-dh-stress: 4
x-dh-attack-modifier: "+1"
x-dh-standard-attack: { name: "Gnashing Teeth", range: "Melee", damage: "2d6+4 phy" }
x-dh-experiences: ["Mimicry +5", "Hungry +3"]
x-dh-features:
  - { name: "Tongue Attack", type: "Action" }
  - { name: "Devour", type: "Action" }
  - { name: "Never Just One", type: "Action" }
---

# Ravenous Mockery

**Tier 2 Standard**

A shapeshifting predator that assumes the appearance of inanimate objects to lure unwary prey into its threat range.

**Motives & Tactics:** Ambush, lie in wait, swallow without chewing, take on an unassuming shape

| Difficulty | Thresholds | HP | Stress |
| :--- | :--- | :--- | :--- |
| 14 | 8/19 | 4 | 4 |

- **ATK:** +1
- **Gnashing Teeth:** Melee | 2d6+4 phy
- **Experience:** Mimicry +5, Hungry +3

## Features

- **Tongue Attack - Action:** Mark a Stress to attack a creature within Close range. On a success, the target is pulled into Melee range with the Mockery and [Restrained](../../../core-mechanics/conditions.md#restrained) until they escape with a successful Strength Roll, and you can spend a Fear to activate the Mockery’s Devour feature against the target.
- **Devour - Action:** Attack a target within Melee range. On a success, the Mockery Swallows the target. While Swallowed, the target is [Restrained](../../../core-mechanics/conditions.md#restrained) and marks a HP when the Mockery is spotlighted. The Mockery disgorges all Swallowed creatures when it takes Major or Severe damage.
- **Never Just One - Action:** Spend a Fear to reveal that another object on the battlefield has been a Ravenous Mockery the whole time, then immediately spotlight it.
