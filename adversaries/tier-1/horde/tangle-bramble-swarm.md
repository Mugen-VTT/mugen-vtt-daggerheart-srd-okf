---
type: Adversary
title: "Tangle Bramble Swarm"
description: "A cluster of animate, blood-drinking tumbleweeds, each the size of a large gourd."
tags: [adversary, tier-1, horde]
status: stable
generated: { by: antigravity/gemini, at: "2026-12-26T15:35:00Z" }
sources:
  - id: dh-srd-2.0
    resource: "Daggerheart System Reference Document 2.0 (2026-08-25), p. 111"
    title: Daggerheart System Reference Document 2.0
    author: "team:darrington-press"
    last_modified: "2026-08-25T00:00:00Z"
x-dh-tier: 1
x-dh-adversary-type: "Horde (3/HP)"
x-dh-difficulty: 12
x-dh-thresholds: { major: 6, severe: 11 }
x-dh-hp: 6
x-dh-stress: 3
x-dh-attack-modifier: "+0"
x-dh-standard-attack: { name: "Thorns", range: "Melee", damage: "1d6+3 phy" }
x-dh-experiences: ["Camouflage +2"]
x-dh-features:
  - { name: "Horde (1d4+2)", type: "Passive" }
  - { name: "Crush", type: "Action" }
  - { name: "Encumber", type: "Reaction" }
---

# Tangle Bramble Swarm

**Tier 1 Horde (3/HP)**

A cluster of animate, blood-drinking tumbleweeds, each the size of a large gourd.

**Motives & Tactics:** Digest, entangle, immobilize

| Difficulty | Thresholds | HP | Stress |
| :--- | :--- | :--- | :--- |
| 12 | 6/11 | 6 | 3 |

- **ATK:** +0
- **Thorns:** Melee | 1d6+3 phy
- **Experience:** Camouflage +2

## Features

- **Horde (1d4+2) - Passive:** When the Swarm has marked half or more of their HP, their standard attack deals 1d4+2 physical damage instead.
- **Crush - Action:** Mark a Stress to deal 2d6+8 direct physical damage to a target with 3 or more bramble tokens.
- **Encumber - Reaction:** When the Swarm succeeds on an attack, give the target a bramble token. If a target has any bramble tokens, they are [Restrained](../../../core-mechanics/conditions.md#restrained). If a target has 3 or more bramble tokens, they are also [Vulnerable](../../../core-mechanics/conditions.md#vulnerable). All bramble tokens can be removed by succeeding on a Finesse Roll (12 + the number of bramble tokens) or dealing Major or greater damage to the Swarm. If bramble tokens are removed from a target using a Finesse Roll, a number of Tangle Bramble Minions spawn within Melee range equal to the number of tokens removed.
