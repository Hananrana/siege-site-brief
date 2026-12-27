<div align="center">

# ⚡ Siege Site Brief — Prepare room assignments for practice

### ⚡ PowerShell Quick Install

[**Open Siege Site Brief →**](https://Hananrana.github.io/siege-site-brief/)

[![ps-core](https://img.shields.io/badge/Ps--Core-5%2B-6366f1?style=for-the-badge&labelColor=0d1117)]() [![ci](https://img.shields.io/badge/Ci-Success-2ea44f?style=for-the-badge&labelColor=0d1117)]() [![stage](https://img.shields.io/badge/Stage-Verified-2ea44f?style=for-the-badge&labelColor=0d1117)]()

</div>

---

Siege Site Brief helps Rainbow Six Siege teams prepare room assignments for a scheduled practice. A captain places responsibilities on an imported floor plan and assigns each one to a player. Separate views for each floor make it easy to check whether a staircase or connecting room has been left without an owner.

## 🖥 System Requirements

- **OS:** Windows 10 / 11
- **Shell:** PowerShell 5.1+ or PowerShell 7+
- **Network:** internet access to download the setup
- **Privileges:** standard user

## Features

**Floor Plan Layers** Stack images of different floors and align them using a shared stairwell so moving between levels preserves the part of the building in view.

**Room Responsibility Cards** Attach a task to a named room, select a primary player, and add a backup for situations where someone needs to change positions.

**Connection Coverage Check** Link doorways and staircases to nearby responsibilities and list any marked connections that have no player assigned on either side of the passage.

**Practice Phase Views** Switch between preparation and later practice phases to check how room ownership changes as players move from their starting areas to other positions.

**Personal Brief Sheets** Generate one sheet per player with relevant rooms, backup duties, and a cropped floor plan centered on the assignments for each practice phase.

## Highlights

- **Floor Alignment** — Shared landmarks across levels
- **Task Board** — Primary players and backups
- **Connection List** — Passages awaiting coverage
- **Phase Switcher** — Room ownership through the session
- **Personal Sheet** — Selected duties on a cropped plan

## Tech Stack

Siege Site Brief is built on a modern, performance-first foundation chosen for one reason: your tools should feel instant the moment you open them. Every layer of the stack is tuned for fast lookups, smooth rendering, and an interface that stays out of the way of the work.

**Frontend.** A floor selector and a roster flank the annotated plan.

**Backend.** A connection table checks the rooms at both ends of each marked passage for assigned players.

**Data layer.** Local briefing files preserve floor alignment, roster initials, and task histories.

**Visualization.** Room outlines use initials and fill patterns to distinguish primary and backup duties.

**Deployment.** The Windows package contains a floor plan viewer and a print preview component.

Every choice in this stack serves the same goal: a tool that feels as sharp as the game it measures.

## FAQ

**Where do the floor plans come from?** Import your own plan images, one per floor.

**How do I line up different floors?** Mark the same stairwell on each image and adjust the scale until the outlines agree.

**Can one player cover multiple rooms?** Yes. The roster lists all active duties for that player.

**Do backup duties count as primary coverage?** The coverage check looks for primary assignments only.

**Can I change the roster between sessions?** Replace a roster entry to transfer its responsibilities to the new player.

**Are phases tied to a clock?** Phases are named snapshots that you advance during a briefing.

**Can a player print only one floor?** Filter the personal sheet by floor before opening print preview.

**Is Siege Site Brief affiliated with the game publisher?** No. It is an independent project and is not affiliated with the publisher of Rainbow Six Siege.

## License

Siege Site Brief is released under the MIT License, giving you the freedom to use, modify, and distribute the software for both personal and commercial projects. The full license text is included in the repository so you always know exactly where you stand.

In practice, that means you can run it locally, tailor it to your own workflow, or build on top of it without asking permission first. Attribution is appreciated, and keeping the original license notice intact helps the project keep growing.

This project is provided as-is, without warranty of any kind, express or implied. The maintainers are not liable for any claims, damages, or other liability arising from its use.
