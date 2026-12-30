---
type: Adversary
title: "Soul-Shattered Mage"
description: "A spellcaster with a psyche broken by knowledge best left hidden."
tags: [adversary, tier-1, solo]
status: stable
generated: { by: antigravity/gemini, at: "2026-12-26T15:35:00Z" }
sources:
  - id: dh-srd-2.0
    resource: "Daggerheart System Reference Document 2.0 (2026-08-25), p. 110"
    title: Daggerheart System Reference Document 2.0
    author: "team:darrington-press"
    last_modified: "2026-08-25T00:00:00Z"
x-dh-tier: 1
x-dh-adversary-type: "Solo"
x-dh-difficulty: 12
x-dh-thresholds: { major: 8, severe: 15 }
x-dh-hp: 6
x-dh-stress: 5
x-dh-attack-modifier: "+2"
x-dh-standard-attack: { name: "Wormwood Staff", range: "Far", damage: "1d12 mag" }
x-dh-experiences: ["Forbidden Knowledge +2"]
x-dh-features:
  - { name: "Relentless (3)", type: "Passive" }
  - { name: "Broken Magic", type: "Action" }
  - { name: "Feel My Pain", type: "Reaction" }
---

# Soul-Shattered Mage

**Tier 1 Solo**

A spellcaster with a psyche broken by knowledge best left hidden.

**Motives & Tactics:** Babble in an unknown language, laugh unsettlingly, wield power beyond control

| Difficulty | Thresholds | HP | Stress |
| :--- | :--- | :--- | :--- |
| 12 | 8/15 | 6 | 5 |

- **ATK:** +2
- **Wormwood Staff:** Far | 1d12 mag
- **Experience:** Forbidden Knowledge +2

## Features

- **Relentless (3) - Passive:** The Mage can be spotlighted up to three times per GM turn. Spend Fear as usual to spotlight them.
- **Broken Magic - Action:** Mark a Stress to roll a d6. The Mage uses the corresponding move: 1–2: Dimension Rift. Choose a target within Far range. The target teleports to a point you choose within Close range of their original position and takes 2d6 direct magic damage as their body and mind reassemble. 3–4: Time Dilation. Choose a group of PCs within Far range. Each target is Slowed until they roll with Hope. While Slowed, a target is [Vulnerable](../../../core-mechanics/conditions.md#vulnerable) and must mark a Stress when they move. 5–6: Discordant Visions. Make an attack against up to three targets within Close range. Targets the Mage succeeds against take 2d8 direct magic damage.
- **Feel My Pain - Reaction:** When the Mage marks HP, roll a number of d6s equal to the number of Stress the Mage has marked. The Mage deals direct magic damage equal to the total result to all PCs within Very Close range.
