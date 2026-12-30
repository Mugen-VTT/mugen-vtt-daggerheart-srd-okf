---
type: Adversary
title: "Landshark Behemoth"
description: "A landshark that’s lived long enough to become a large burrowing monstrosity with steely hide and razor-sharp teeth."
tags: [adversary, tier-2, solo]
status: stable
generated: { by: antigravity/gemini, at: "2026-12-26T15:35:00Z" }
sources:
  - id: dh-srd-2.0
    resource: "Daggerheart System Reference Document 2.0 (2026-08-25), p. 125"
    title: Daggerheart System Reference Document 2.0
    author: "team:darrington-press"
    last_modified: "2026-08-25T00:00:00Z"
x-dh-tier: 2
x-dh-adversary-type: "Solo"
x-dh-difficulty: 15
x-dh-thresholds: { major: 15, severe: 28 }
x-dh-hp: 10
x-dh-stress: 4
x-dh-attack-modifier: "+2"
x-dh-standard-attack: { name: "Toothy Maw", range: "Very Close", damage: "2d12+6 phy" }
x-dh-experiences: ["Subterranean +4", "Bloodthirsty +3"]
x-dh-features:
  - { name: "Relentless (3)", type: "Passive" }
  - { name: "Deep Diver", type: "Passive" }
  - { name: "Steel-Skinned", type: "Passive" }
  - { name: "Forceful Eruption", type: "Action" }
---

# Landshark Behemoth

**Tier 2 Solo**

A landshark that’s lived long enough to become a large burrowing monstrosity with steely hide and razor-sharp teeth.

**Motives & Tactics:** Bite, burrow, burst out of the ground

| Difficulty | Thresholds | HP | Stress |
| :--- | :--- | :--- | :--- |
| 15 | 15/28 | 10 | 4 |

- **ATK:** +2
- **Toothy Maw:** Very Close | 2d12+6 phy
- **Experience:** Subterranean +4, Bloodthirsty +3

## Features

- **Relentless (3) - Passive:** The Behemoth can be spotlighted up to three times per GM turn. Spend Fear as usual to spotlight it.
- **Deep Diver - Passive:** The Behemoth can move through the ground as easily as over it. When the Behemoth moves, it can choose to burrow or surface. While underground, the Behemoth is immune to damage but can’t attack.
- **Steel-Skinned - Passive:** All damage dealt to the Behemoth is reduced by one threshold.
- **Forceful Eruption - Action:** The Behemoth erupts from the ground, forcing each PC within Very Close range to succeed on an Agility Reaction Roll or be knocked over, becoming [Vulnerable](../../../core-mechanics/conditions.md#vulnerable) until they make an action roll. For each PC made [Vulnerable](../../../core-mechanics/conditions.md#vulnerable) in this way, you gain a Fear.
