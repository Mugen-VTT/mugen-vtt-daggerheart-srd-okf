---
type: Adversary
title: "Doppelhound"
description: "A vicious magical canid that has glowing eyes and two barbed, whiplike tails. It confuses enemies by conjuring an illusory duplicate of itself."
tags: [adversary, tier-2, skulk]
status: stable
generated: { by: antigravity/gemini, at: "2026-12-26T15:35:00Z" }
sources:
  - id: dh-srd-2.0
    resource: "Daggerheart System Reference Document 2.0 (2026-08-25), p. 117"
    title: Daggerheart System Reference Document 2.0
    author: "team:darrington-press"
    last_modified: "2026-08-25T00:00:00Z"
x-dh-tier: 2
x-dh-adversary-type: "Skulk"
x-dh-difficulty: 14
x-dh-thresholds: { major: 9, severe: 17 }
x-dh-hp: 4
x-dh-stress: 5
x-dh-attack-modifier: "+3"
x-dh-standard-attack: { name: "Barbed Tail Whip", range: "Very Close", damage: "2d8+2 phy" }
x-dh-experiences: ["Shadows +3"]
x-dh-features:
  - { name: "Blink Beast", type: "Passive" }
  - { name: "Double Strike", type: "Action" }
---

# Doppelhound

**Tier 2 Skulk**

A vicious magical canid that has glowing eyes and two barbed, whiplike tails. It confuses enemies by conjuring an illusory duplicate of itself.

**Motives & Tactics:** Ambush prey, kill for sport, play with food, trick and deceive

| Difficulty | Thresholds | HP | Stress |
| :--- | :--- | :--- | :--- |
| 14 | 9/17 | 4 | 5 |

- **ATK:** +3
- **Barbed Tail Whip:** Very Close | 2d8+2 phy
- **Experience:** Shadows +3

## Features

- **Blink Beast - Passive:** When combat begins, place a duplicate within Close range of the Doppelhound. The Doppelhound occupies both its place and its duplicate’s. The duplicate can move when the Doppelhound is spotlighted, and the Doppelhound can target enemies with attacks as if it were in its duplicate’s place. When the Doppelhound or duplicate is attacked, the attacker rolls a d6. On an even result, they target the Doppelhound. On an odd result, they target the duplicate, and the attack fails. If an attack succeeds against the Doppelhound, the duplicate is dispelled until you spend a Fear to conjure it again.
- **Double Strike - Action:** Mark a Stress to make two standard attacks. If both attacks succeed against the same target, combine the damage.
