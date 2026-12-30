---
type: Adversary
title: "Vampire Bat Swarm"
description: "A cloud of blood-sucking bats."
tags: [adversary, tier-3, horde]
status: stable
generated: { by: antigravity/gemini, at: "2026-12-26T15:35:00Z" }
sources:
  - id: dh-srd-2.0
    resource: "Daggerheart System Reference Document 2.0 (2026-08-25), p. 142"
    title: Daggerheart System Reference Document 2.0
    author: "team:darrington-press"
    last_modified: "2026-08-25T00:00:00Z"
x-dh-tier: 3
x-dh-adversary-type: "Horde (5/HP)"
x-dh-difficulty: 15
x-dh-thresholds: { major: 16, severe: 30 }
x-dh-hp: 8
x-dh-stress: 3
x-dh-attack-modifier: "+1"
x-dh-standard-attack: { name: "Fangs", range: "Melee", damage: "3d6+6 phy" }
x-dh-experiences: ["Blood +3"]
x-dh-features:
  - { name: "Horde (2d6)", type: "Passive" }
  - { name: "Blinding Multitude", type: "Passive" }
  - { name: "Bloodsuckers", type: "Reaction" }
---

# Vampire Bat Swarm

**Tier 3 Horde (5/HP)**

A cloud of blood-sucking bats.

**Motives & Tactics:** Blot out the moon, murmur, spread disease

| Difficulty | Thresholds | HP | Stress |
| :--- | :--- | :--- | :--- |
| 15 | 16/30 | 8 | 3 |

- **ATK:** +1
- **Fangs:** Melee | 3d6+6 phy
- **Experience:** Blood +3

## Features

- **Horde (2d6) - Passive:** When the Swarm has marked half or more of its HP, its standard attack deals 2d6 physical damage instead.
- **Blinding Multitude - Passive:** The Swarm is so thick it blocks the vision of anyone it interacts with. Creatures within Melee range have disadvantage on attacks made against adversaries other than the Swarm.
- **Bloodsuckers - Reaction:** When the Swarm deals damage to a target, you can mark a Stress to have the Swarm feed. The target marks an additional HP, and the Swarm clears a HP.
