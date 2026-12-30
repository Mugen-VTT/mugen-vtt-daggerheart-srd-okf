---
type: Adversary
title: "Jagged Knife Kneebreaker"
description: "An imposing brawler carrying a large club."
tags: [adversary, tier-1, bruiser]
status: stable
generated: { by: antigravity/gemini, at: "2026-12-26T15:35:00Z" }
sources:
  - id: dh-srd-2.0
    resource: "Daggerheart System Reference Document 2.0 (2026-08-25), p. 102"
    title: Daggerheart System Reference Document 2.0
    author: "team:darrington-press"
    last_modified: "2026-08-25T00:00:00Z"
x-dh-tier: 1
x-dh-adversary-type: "Bruiser"
x-dh-difficulty: 12
x-dh-thresholds: { major: 7, severe: 14 }
x-dh-hp: 7
x-dh-stress: 4
x-dh-attack-modifier: "−3"
x-dh-standard-attack: { name: "Club", range: "Melee", damage: "1d4+6 phy" }
x-dh-experiences: ["Thief +2", "Unveiled Threats +3"]
x-dh-features:
  - { name: "I’ve Got ’Em", type: "Passive" }
  - { name: "Hold Them Down", type: "Action" }
---

# Jagged Knife Kneebreaker

**Tier 1 Bruiser**

An imposing brawler carrying a large club.

**Motives & Tactics:** Grapple, intimidate, profit, steal

| Difficulty | Thresholds | HP | Stress |
| :--- | :--- | :--- | :--- |
| 12 | 7/14 | 7 | 4 |

- **ATK:** −3
- **Club:** Melee | 1d4+6 phy
- **Experience:** Thief +2, Unveiled Threats +3

## Features

- **I’ve Got ’Em - Passive:** Creatures [Restrained](../../../core-mechanics/conditions.md#restrained) by the Kneebreaker take double damage from attacks by other adversaries.
- **Hold Them Down - Action:** Make an attack against a target within Melee range. On a success, the target takes no damage but is [Restrained](../../../core-mechanics/conditions.md#restrained) and [Vulnerable](../../../core-mechanics/conditions.md#vulnerable). The target can break free, clearing both conditions, with a successful Strength Roll or is freed automatically if the Kneebreaker takes Major or greater damage.
