---
type: Adversary
title: "Sprite"
description: "A tiny winged warrior that attacks trespassers with poison-tipped arrows."
tags: [adversary, tier-2, minion]
status: stable
generated: { by: antigravity/gemini, at: "2026-12-26T15:35:00Z" }
sources:
  - id: dh-srd-2.0
    resource: "Daggerheart System Reference Document 2.0 (2026-08-25), p. 128"
    title: Daggerheart System Reference Document 2.0
    author: "team:darrington-press"
    last_modified: "2026-08-25T00:00:00Z"
x-dh-tier: 2
x-dh-adversary-type: "Minion"
x-dh-difficulty: 13
x-dh-thresholds: "None"
x-dh-hp: 1
x-dh-stress: 1
x-dh-attack-modifier: "+0"
x-dh-standard-attack: { name: "Needle-Sharp Arrows", range: "Close", damage: "5 phy" }
x-dh-experiences: ["Stealth +2", "Vengeance +2"]
x-dh-features:
  - { name: "Minion (5)", type: "Passive" }
  - { name: "Art of Invisibility", type: "Action" }
  - { name: "Dream Petal Poison", type: "Action" }
---

# Sprite

**Tier 2 Minion**

A tiny winged warrior that attacks trespassers with poison-tipped arrows.

**Motives & Tactics:** Avoid detection, let the poison do its work, protect the wilderness

| Difficulty | Thresholds | HP | Stress |
| :--- | :--- | :--- | :--- |
| 13 | None | 1 | 1 |

- **ATK:** +0
- **Needle-Sharp Arrows:** Close | 5 phy
- **Experience:** Stealth +2, Vengeance +2

## Features

- **Minion (5) - Passive:** The Sprite is defeated when they take any damage. For every 5 damage a PC deals to the Sprite, the PC defeats an additional Minion within range the attack would succeed against.
- **Art of Invisibility - Action:** Spend a Fear to make the Sprite [Hidden](../../../core-mechanics/conditions.md#hidden) until they attack.
- **Dream Petal Poison - Action:** When the Sprite succeeds on a standard attack, you can spend a Fear to make the target Sleepy until the target takes damage. While Sleepy, the target must make a Presence Reaction Roll before they make an action roll. On a failure, they must mark 2 Stress or fall asleep until they take damage.
