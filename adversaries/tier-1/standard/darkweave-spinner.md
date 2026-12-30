---
type: Adversary
title: "Darkweave Spinner"
description: "A boar-sized arachnid woven from primordial shadow-silk."
tags: [adversary, tier-1, standard]
status: stable
generated: { by: antigravity/gemini, at: "2026-12-26T15:35:00Z" }
sources:
  - id: dh-srd-2.0
    resource: "Daggerheart System Reference Document 2.0 (2026-08-25), p. 99"
    title: Daggerheart System Reference Document 2.0
    author: "team:darrington-press"
    last_modified: "2026-08-25T00:00:00Z"
x-dh-tier: 1
x-dh-adversary-type: "Standard"
x-dh-difficulty: 12
x-dh-thresholds: { major: 6, severe: 9 }
x-dh-hp: 4
x-dh-stress: 3
x-dh-attack-modifier: "+1"
x-dh-standard-attack: { name: "Fangs", range: "Melee", damage: "1d8+1 phy" }
x-dh-experiences: ["Holes +2", "Webs +2"]
x-dh-features:
  - { name: "Wrap in Shadow-Silk", type: "Action" }
  - { name: "Shadow Fang", type: "Reaction" }
---

# Darkweave Spinner

**Tier 1 Standard**

A boar-sized arachnid woven from primordial shadow-silk.

**Motives & Tactics:** Bite, stick to the darkness

| Difficulty | Thresholds | HP | Stress |
| :--- | :--- | :--- | :--- |
| 12 | 6/9 | 4 | 3 |

- **ATK:** +1
- **Fangs:** Melee | 1d8+1 phy
- **Experience:** Holes +2, Webs +2

## Features

- **Wrap in Shadow-Silk - Action:** Mark a Stress to make an attack against a target within Melee range. On a success, the target is [Vulnerable](../../../core-mechanics/conditions.md#vulnerable) and [Restrained](../../../core-mechanics/conditions.md#restrained) until they succeed on a Strength Roll (10).
- **Shadow Fang - Reaction:** When the Spinner makes a successful attack against a target within Melee range, you can spend a Fear to make the target Shaky until they succeed on an Instinct Roll (10). While Shaky, the target has disadvantage on attack rolls.
