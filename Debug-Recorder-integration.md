# Debug Recorder integration

[Dxcufgb's Debug Recorder](https://github.com/dxcufgb/FoundryVTT-debug-recorder) is a GM tool that records debug data into one file you can attach to a bug report. This page lists what this module adds to that file.

This integration is optional and has no dependency. Without Dxcufgb's Debug Recorder the tracker works exactly the same. While a GM records, the tracker adds counts and settings only: no names, ids, images or text.

**Snapshot**

- Whether you are a GM, and whether you are the responsible GM
- **Tracker:** shown, expanded, dragging, render count
- **Last render:** layout, vertical, chips, empty slots, +N, expanded, started
- The number of cached video thumbnails and active death flames
- **Reveals:** loaded and the number of combats, for everyone; the number of revealed combatants, for a GM only
- **Combat:** started, round, turn
- **For a GM only:** turns, hidden in tracker, defeated, down, dead, hostiles standing / total
- The number of combats in the world, and of token badges
- **Encounter:** tracked combats, asking, skipping, positions tracked

**Breadcrumbs:** `tracker.render`, `tracker.hide` (reason), `tracker.toggle`, `tracker.action` (button), `tracker.goToTurn`, `tracker.position`, `tracker.fallen`, `chip.click`, `flames.spawn`, `reveal.add`, `combat.start`, `combat.turn`, `combat.delete`, `encounter.ask`, `encounter.answer`, `skipDead.start`, `skipDead.done`, `error.caught` (area plus error type)
