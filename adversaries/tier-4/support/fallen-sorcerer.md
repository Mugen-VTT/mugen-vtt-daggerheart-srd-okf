---
type: Adversary
title: "Fallen Sorcerer"
description: "A powerful mage bound by the bargains they made in life."
tags: [adversary, tier-4, support]
status: stable
generated: { by: antigravity/gemini, at: "2026-12-26T15:35:00Z" }
sources:
  - id: dh-srd-2.0
    resource: "Daggerheart System Reference Document 2.0 (2026-08-25), p. 148"
    title: Daggerheart System Reference Document 2.0
    author: "team:darrington-press"
    last_modified: "2026-08-25T00:00:00Z"
x-dh-tier: 4
x-dh-adversary-type: "Support"
x-dh-difficulty: 19
x-dh-thresholds: { major: 26, severe: 42 }
x-dh-hp: 6
x-dh-stress: 5
x-dh-attack-modifier: "+4"
x-dh-standard-attack: { name: "Corrupted Staff", range: "Far", damage: "4d6+10 mag" }
x-dh-experiences: ["Ancient Knowledge +2"]
x-dh-features:
  - { name: "Conflagration", type: "Action" }
  - { name: "Nightmare Tableau", type: "Action" }
  - { name: "Slippery", type: "Reaction" }
  - { name: "Shackles of Guilt", type: "Reaction" }
---

# Fallen Sorcerer

**Tier 4 Support**

A powerful mage bound by the bargains they made in life.

**Motives & Tactics:** Acquire, dishearten, dominate, torment

| Difficulty | Thresholds | HP | Stress |
| :--- | :--- | :--- | :--- |
| 19 | 26/42 | 6 | 5 |

- **ATK:** +4
- **Corrupted Staff:** Far | 4d6+10 mag
- **Experience:** Ancient Knowledge +2

## Features

- **Conflagration - Action:** Spend a Fear to unleash an all-consuming firestorm and make an attack against all targets within Close range. Targets the Sorcerer succeeds against take 2d10+6 direct magic damage.
- **Nightmare Tableau - Action:** Mark a Stress to trap a target within Far range in a powerful illusion of their worst fears. While trapped, the target is [Restrained](../../../core-mechanics/conditions.md#restrained) and [Vulnerable](../../../core-mechanics/conditions.md#vulnerable) until they break free, ending both conditions, with a successful Instinct Roll.
- **Slippery - Reaction:** When the Sorcerer takes damage from an attack, they can teleport up to Far range.
- **Shackles of Guilt - Reaction:** Countdown (Loop 2d6). When the Sorcerer is in the spotlight for the first time, activate the countdown. When it triggers, all targets within Far range become [Vulnerable](../../../core-mechanics/conditions.md#vulnerable) and must mark a Stress as they relive their greatest regrets. A target can break free from their regret with a successful Presence or Strength Roll. When a PC fails to break free, they lose a Hope.
