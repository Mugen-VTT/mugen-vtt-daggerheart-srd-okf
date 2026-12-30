---
type: Adversary
title: "Rugaru"
description: "A wolf-headed humanoid cursed by the gods to prowl the swamps in search of blood."
tags: [adversary, tier-1, solo]
status: stable
generated: { by: antigravity/gemini, at: "2026-12-26T15:35:00Z" }
sources:
  - id: dh-srd-2.0
    resource: "Daggerheart System Reference Document 2.0 (2026-08-25), p. 108"
    title: Daggerheart System Reference Document 2.0
    author: "team:darrington-press"
    last_modified: "2026-08-25T00:00:00Z"
x-dh-tier: 1
x-dh-adversary-type: "Solo"
x-dh-difficulty: 14
x-dh-thresholds: { major: 7, severe: 14 }
x-dh-hp: 8
x-dh-stress: 4
x-dh-attack-modifier: "+4"
x-dh-standard-attack: { name: "Snapping Jaws", range: "Melee", damage: "2d8+4 phy" }
x-dh-experiences: ["Swamps +3"]
x-dh-features:
  - { name: "Relentless (3)", type: "Passive" }
  - { name: "Child of Night", type: "Passive" }
  - { name: "Bloodthirsty", type: "Passive" }
  - { name: "Howl at the Moon", type: "Action" }
  - { name: "Flesh Ripper", type: "Action" }
---

# Rugaru

**Tier 1 Solo**

A wolf-headed humanoid cursed by the gods to prowl the swamps in search of blood.

**Motives & Tactics:** Blaspheme, go for the throat, stalk, terrorize

| Difficulty | Thresholds | HP | Stress |
| :--- | :--- | :--- | :--- |
| 14 | 7/14 | 8 | 4 |

- **ATK:** +4
- **Snapping Jaws:** Melee | 2d8+4 phy
- **Experience:** Swamps +3

## Features

- **Relentless (3) - Passive:** The Rugaru can be spotlighted up to three times per GM turn. Spend Fear as usual to spotlight them.
- **Child of Night - Passive:** While in moonlight, the Rugaru gains a +2 bonus to their Difficulty.
- **Bloodthirsty - Passive:** When a PC marks HP from the Rugaru’s standard attack, add a token to this stat block. The Rugaru gains a bonus to attack rolls equal to the number of tokens on this stat block. Clear all tokens when the Rugaru takes Severe damage.
- **Howl at the Moon - Action:** Mark a Stress to force each PC within Far range to make a Presence Reaction Roll (15). Targets who fail lose a Hope. Gain a Fear for each Hope lost. If a PC has no Hope, they must mark a Stress and become [Vulnerable](../../../core-mechanics/conditions.md#vulnerable) until they roll with Hope.
- **Flesh Ripper - Action:** Mark a Stress to make an attack against a target within Melee range. On a success, deal 1d12+2 direct physical damage.
