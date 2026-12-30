---
type: Adversary
title: "Demon of Despair"
description: "A cloaked demon-creature with long limbs, seeping shadows."
tags: [adversary, tier-3, skulk]
status: stable
generated: { by: antigravity/gemini, at: "2026-12-26T15:35:00Z" }
sources:
  - id: dh-srd-2.0
    resource: "Daggerheart System Reference Document 2.0 (2026-08-25), p. 133"
    title: Daggerheart System Reference Document 2.0
    author: "team:darrington-press"
    last_modified: "2026-08-25T00:00:00Z"
x-dh-tier: 3
x-dh-adversary-type: "Skulk"
x-dh-difficulty: 17
x-dh-thresholds: { major: 18, severe: 35 }
x-dh-hp: 6
x-dh-stress: 5
x-dh-attack-modifier: "+3"
x-dh-standard-attack: { name: "Miasma Bolt", range: "Far", damage: "3d6+1 mag" }
x-dh-experiences: ["Manipulation +3"]
x-dh-features:
  - { name: "Depths of Despair", type: "Passive" }
  - { name: "Your Struggle Is Pointless", type: "Action" }
  - { name: "Your Friends Will Fail You", type: "Reaction" }
  - { name: "Momentum", type: "Reaction" }
---

# Demon of Despair

**Tier 3 Skulk**

A cloaked demon-creature with long limbs, seeping shadows.

**Motives & Tactics:** Make fear contagious, stick to the shadows, undermine resolve

| Difficulty | Thresholds | HP | Stress |
| :--- | :--- | :--- | :--- |
| 17 | 18/35 | 6 | 5 |

- **ATK:** +3
- **Miasma Bolt:** Far | 3d6+1 mag
- **Experience:** Manipulation +3

## Features

- **Depths of Despair - Passive:** The Demon deals double damage to PCs with 0 Hope.
- **Your Struggle Is Pointless - Action:** Spend a Fear to weigh down the spirits of all PCs within Far range. All targets affected replace their Hope Die with a d8 until they roll a success with Hope or their next rest.
- **Your Friends Will Fail You - Reaction:** When a PC fails with Fear, you can mark a Stress to cause all other PCs within Close range to lose a Hope.
- **Momentum - Reaction:** When the Demon makes a successful attack against a PC, you gain a Fear.
