---
type: Adversary
title: "Assassin Poisoner"
description: "A cunning scoundrel skilled in both poisons and ambushing."
tags: [adversary, tier-2, skulk]
status: stable
generated: { by: antigravity/gemini, at: "2026-12-26T15:35:00Z" }
sources:
  - id: dh-srd-2.0
    resource: "Daggerheart System Reference Document 2.0 (2026-08-25), p. 114"
    title: Daggerheart System Reference Document 2.0
    author: "team:darrington-press"
    last_modified: "2026-08-25T00:00:00Z"
x-dh-tier: 2
x-dh-adversary-type: "Skulk"
x-dh-difficulty: 14
x-dh-thresholds: { major: 8, severe: 16 }
x-dh-hp: 4
x-dh-stress: 4
x-dh-attack-modifier: "+3"
x-dh-standard-attack: { name: "Poisoned Throwing Dagger", range: "Close", damage: "2d8+1 phy" }
x-dh-experiences: ["Intrusion +2"]
x-dh-features:
  - { name: "Grindletooth Venom", type: "Passive" }
  - { name: "Out of Nowhere", type: "Passive" }
  - { name: "Fumigation", type: "Action" }
---

# Assassin Poisoner

**Tier 2 Skulk**

A cunning scoundrel skilled in both poisons and ambushing.

**Motives & Tactics:** Anticipate, get paid, kill, taint food and water

| Difficulty | Thresholds | HP | Stress |
| :--- | :--- | :--- | :--- |
| 14 | 8/16 | 4 | 4 |

- **ATK:** +3
- **Poisoned Throwing Dagger:** Close | 2d8+1 phy
- **Experience:** Intrusion +2

## Features

- **Grindletooth Venom - Passive:** Targets who mark HP from the Assassin’s attacks are [Vulnerable](../../../core-mechanics/conditions.md#vulnerable) until they clear a HP.
- **Out of Nowhere - Passive:** The Assassin has advantage on attacks if they are [Hidden](../../../core-mechanics/conditions.md#hidden).
- **Fumigation - Action:** Drop a smoke bomb that fills the air within Close range with smoke, Dizzying all targets in this area. Dizzied targets have disadvantage on their next action roll, then clear the condition.
