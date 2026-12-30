---
type: Adversary
title: "Shapeshifting Fiend"
description: "An evil entity who impersonates a trusted figure."
tags: [adversary, tier-3, social]
status: stable
generated: { by: antigravity/gemini, at: "2026-12-26T15:35:00Z" }
sources:
  - id: dh-srd-2.0
    resource: "Daggerheart System Reference Document 2.0 (2026-08-25), p. 140"
    title: Daggerheart System Reference Document 2.0
    author: "team:darrington-press"
    last_modified: "2026-08-25T00:00:00Z"
x-dh-tier: 3
x-dh-adversary-type: "Social"
x-dh-difficulty: 17
x-dh-thresholds: { major: 20, severe: 32 }
x-dh-hp: 4
x-dh-stress: 8
x-dh-attack-modifier: "+3"
x-dh-standard-attack: { name: "Hidden Blade", range: "Melee", damage: "3d8+3 phy" }
x-dh-experiences: ["Manipulate +3", "Mimic +2"]
x-dh-features:
  - { name: "Fiendish Nature", type: "Passive" }
  - { name: "Impersonate", type: "Action" }
  - { name: "Turn Invisible", type: "Action" }
  - { name: "Backhanded Guidance", type: "Reaction" }
  - { name: "Exposed! (Phase Change)", type: "Reaction" }
---

# Shapeshifting Fiend

**Tier 3 Social**

An evil entity who impersonates a trusted figure.

**Motives & Tactics:** Impersonate, sow discord, tempt betrayal

| Difficulty | Thresholds | HP | Stress |
| :--- | :--- | :--- | :--- |
| 17 | 20/32 | 4 | 8 |

- **ATK:** +3
- **Hidden Blade:** Melee | 3d8+3 phy
- **Experience:** Manipulate +3, Mimic +2

## Features

- **Fiendish Nature - Passive:** The Fiend has resistance to magic damage and can’t be fooled by magic illusions.
- **Impersonate - Action:** Spend a Fear to have the Fiend magically transform into a humanoid they have previously interacted with. A PC who targets the Fiend while they’re in the form of a person the PC cares for must succeed on an Instinct Reaction Roll or the attack fails and the PC must mark a Stress.
- **Turn Invisible - Action:** Mark a Stress to make the Fiend [Hidden](../../../core-mechanics/conditions.md#hidden) until they make an action roll or take damage.
- **Backhanded Guidance - Reaction:** When a PC makes an action roll while the Fiend is in the scene, you can mark a Stress to add 1d6 to the result of their Fear Die.
- **Exposed! (Phase Change) - Reaction:** When the Fiend is defeated or the PCs discover its true identity, replace the Fiend with Shapeshifting Fiend Revealed and immediately spotlight them.
