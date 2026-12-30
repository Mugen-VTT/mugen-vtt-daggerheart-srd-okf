---
type: Rules
title: "Countdowns"
description: "Standard, dynamic (progress and consequence), and advanced countdown mechanics for tracking time and escalating events."
tags: [rules, gm, running-an-adventure, countdowns]
status: stable
generated: { by: antigravity/gemini, at: "2026-12-26T23:40:00Z" }
sources:
  - id: dh-srd-2.0
    resource: "Daggerheart System Reference Document 2.0 (2026-08-25), p. 91"
    title: Daggerheart System Reference Document 2.0
    author: "team:darrington-press"
    last_modified: "2026-08-25T00:00:00Z"
---

# Countdowns

Countdowns represent a period of time or series of events preceding a future effect. A countdown begins at a starting value. When a countdown advances, it’s reduced by 1. The countdown’s effect is triggered when the countdown reaches 0.

Note: You can track countdowns by “spinning down” dice or ticking off boxes.

Standard countdowns advance every time a player makes an action roll. If an adversary or environment ability refers to a “Countdown [n],” then it means a standard countdown with a starting value of n.

Dynamic countdowns advance by up to 3 depending on the outcomes of action rolls. Consequence countdowns are dynamic countdowns to negative effects. Progress countdowns are dynamic countdowns to positive effects. Dynamic countdowns advance according to this chart:

## Dynamic Countdown Advancement

| Roll Result | Progress Advancement | Consequence Advancement |
| :--- | :--- | :--- |
| Failure with Fear | No advancement | Tick down 3 |
| Failure with Hope | No advancement | Tick down 2 |
| Success with Fear | Tick down 1 | Tick down 1 |
| Success with Hope | Tick down 2 | No advancement |
| Critical Success | Tick down 3 | No advancement |

## Advanced Countdown Features

- Countdowns with randomized starting values
- Loop countdowns that reset to their starting value after their countdown effect is triggered.
- Increasing countdowns that increase their starting value by 1 every time they loop.
- Decreasing countdowns that decrease their starting value by 1 every time they loop.
- Linked progress and consequence countdowns that simultaneously advance according to the same action roll outcomes.
- Long-term countdowns that advance after rests instead of action rolls.
