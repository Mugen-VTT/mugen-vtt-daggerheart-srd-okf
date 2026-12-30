---
type: Adversary
title: "Harbinger of Famine"
description: "A dried-out husk of a body riding atop a withered white horse. They are covered in mouths and surrounded by swarming flies."
tags: [adversary, tier-4, support]
status: stable
generated: { by: antigravity/gemini, at: "2026-12-26T15:35:00Z" }
sources:
  - id: dh-srd-2.0
    resource: "Daggerheart System Reference Document 2.0 (2026-08-25), p. 151"
    title: Daggerheart System Reference Document 2.0
    author: "team:darrington-press"
    last_modified: "2026-08-25T00:00:00Z"
x-dh-tier: 4
x-dh-adversary-type: "Support"
x-dh-difficulty: 18
x-dh-thresholds: { major: 26, severe: 42 }
x-dh-hp: 6
x-dh-stress: 5
x-dh-attack-modifier: "+4"
x-dh-standard-attack: { name: "Barbed Lash", range: "Close", damage: "4d8+10 phy" }
x-dh-experiences: ["Hunger +2", "Thirst +2"]
x-dh-features:
  - { name: "Relentless (2)", type: "Passive" }
  - { name: "Mount", type: "Passive" }
  - { name: "Hunger Pangs", type: "Passive" }
  - { name: "Drain Essence", type: "Action" }
  - { name: "Too Many Mouths", type: "Action" }
  - { name: "Withering Touch", type: "Action" }
---

# Harbinger of Famine

**Tier 4 Support**

A dried-out husk of a body riding atop a withered white horse. They are covered in mouths and surrounded by swarming flies.

**Motives & Tactics:** Drain, impoverish, weaken, wither

| Difficulty | Thresholds | HP | Stress |
| :--- | :--- | :--- | :--- |
| 18 | 26/42 | 6 | 5 |

- **ATK:** +4
- **Barbed Lash:** Close | 4d8+10 phy
- **Experience:** Hunger +2, Thirst +2

## Features

- **Relentless (2) - Passive:** The Harbinger can be spotlighted up to two times per GM turn. Spend Fear as usual to spotlight them.
- **Mount - Passive:** While the Harbinger is on their mount, they gain a +2 bonus to their Difficulty. When the Harbinger takes Severe damage, they’re knocked from their mount. If the Harbinger is unhorsed, their mount disappears until you mark a Stress to summon it again.
- **Hunger Pangs - Passive:** Countdown (Decreasing 6). When the Harbinger appears, activate the countdown. It ticks down when the Harbinger is spotlighted. When it triggers, all PCs within Far range mark a Stress and become Ravenous. While Ravenous, a PC can’t spend Hope until they clear the condition with a successful Instinct Roll.
- **Drain Essence - Action:** Spend a Fear to choose up to three PCs. Each target takes 4d6 magic damage.
- **Too Many Mouths - Action:** Mark a Stress to attack a PC within Melee range. On a success, the Harbinger grabs the target and bites them, dealing 4d6 physical damage and Restraining the target until they break free with a successful Strength Roll.
- **Withering Touch - Action:** Spend a Fear to have the Harbinger caress the face of a [Restrained](../../../core-mechanics/conditions.md#restrained) PC within Melee range. The target marks 2 Stress and either loses a Hope or marks 1d4 HP.
