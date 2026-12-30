---
type: Adversary
title: "Archmage"
description: "A seeker of secret knowledge hidden away in a tome-filled tower."
tags: [adversary, tier-3, solo]
status: stable
generated: { by: antigravity/gemini, at: "2026-12-26T15:35:00Z" }
sources:
  - id: dh-srd-2.0
    resource: "Daggerheart System Reference Document 2.0 (2026-08-25), p. 131"
    title: Daggerheart System Reference Document 2.0
    author: "team:darrington-press"
    last_modified: "2026-08-25T00:00:00Z"
x-dh-tier: 3
x-dh-adversary-type: "Solo"
x-dh-difficulty: 18
x-dh-thresholds: { major: 24, severe: 45 }
x-dh-hp: 5
x-dh-stress: 8
x-dh-attack-modifier: "+5"
x-dh-standard-attack: { name: "Archmage’s Greatstaff", range: "Far", damage: "3d10 mag" }
x-dh-experiences: ["Esoterica +4"]
x-dh-features:
  - { name: "Relentless (3)", type: "Passive" }
  - { name: "Orbiting Aegis", type: "Passive" }
  - { name: "Force Salvo", type: "Action" }
  - { name: "Fireball", type: "Action" }
  - { name: "Counterspell", type: "Reaction" }
---

# Archmage

**Tier 3 Solo**

A seeker of secret knowledge hidden away in a tome-filled tower.

**Motives & Tactics:** Corrupt, destroy, overwhelm with evil power

| Difficulty | Thresholds | HP | Stress |
| :--- | :--- | :--- | :--- |
| 18 | 24/45 | 5 | 8 |

- **ATK:** +5
- **Archmage’s Greatstaff:** Far | 3d10 mag
- **Experience:** Esoterica +4

## Features

- **Relentless (3) - Passive:** The Archmage can be spotlighted up to three times per GM turn. Spend Fear as usual to spotlight them.
- **Orbiting Aegis - Passive:** When the Archmage appears, they conjure six discs of magical energy that orbit around them. Place a d6 Aegis Die on this stat block with the 6 value facing up. When a PC makes a successful attack against the Archmage, roll a d6. If the result is equal to or less than the value of the Aegis Die, tick the Aegis Die down and ignore the damage. A PC can make a Knowledge Roll to tick down the Aegis Die by 1 on a success or by 2 on a success with Hope.
- **Force Salvo - Action:** Spend any number of Fear and roll that many d4s. The Archmage unleashes a number of magical homing force bolts equal to the total result. For each bolt, a creature within Far range marks a HP. The same creature can be targeted by up to three force bolts.
- **Fireball - Action:** Mark any number of Stress to target the same number of PCs within Far range. Each target must succeed on an Agility Reaction Roll or take 4d10 magic damage.
- **Counterspell - Reaction:** When a PC succeeds on a Spellcast Roll, you can spend a Fear to have the Archmage make a reaction roll with a Difficulty equal to the Spellcast Roll’s result. On a success, the PC’s Spellcast Roll fails instead, and you place a token on this stat block. Using this feature again costs additional Fear equal to the number of tokens on this stat block. You can’t Counterspell a critical success.
