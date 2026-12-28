---
layout: default
lang: en_US
title: Mérite Plugin - Changelog
description: Mérite (deserve) plugin changelog
---
Unless otherwise noted, this is likely a minor update to correct spelling or ensure compatibility with Jeedom V4.x

# Changelog

## 28-12-2026
- Added an increment or decrement cron with a condition.

## Initial state
- Merit actions (goal reached) and demerit actions (goal lost) are executed in order, with an optional condition per event
- Events are saved, and the device page layout was redesigned
- “Reset” option per device, without running the demerit actions
- *Is Deserving* is recalculated when the goal changes
- Scenario keyword selector for actions (message, variable, scenario, etc.)
- New “Goal percentage” and “Missing” commands
- Configurable steps as a percentage of the goal
- Regular points: points added or removed on a cron schedule, with an optional condition
- Code cleanup and minimum version of Jeedom 4.3
