# Changelog

## [0.0.5] — 2026-11-11

### Changed
- `/judge` can be given to staff who aren't operators with the permission `judgemod.command.judge`. Needs Camafy 0.1.89.

### Fixed
- A very long combo no longer turns a very low score into a very high one. Combos stop at 1000.

## [0.0.4] — 2026-10-23

### Fixed
- Extra worlds that copy the Nether or the End now need the same level as the originals. Needs Camafy 0.1.45.
- Dimension gates also accept patterns such as `multiworld:*`, `type:` and `kind:`.
- Moving between such worlds no longer pays the exploration reward again.
- Sleeping in several worlds pays only once per night.

## [0.0.3] — 2026-07-18

### Added
- `/judge add`, `/judge reset`, and composure in `/judge get` and `/judge set`.
- Datapack fields `survive_interval_minutes`, `exclusive` and `is_negative`. The condition `player_not_hungry` is now `player_food_full`.

### Fixed
- Hitting villagers or golems, breaking workstations and killing players now cost score. These rules never fired.
- Spawners and the Hero of the Village effect no longer give endless score, and item gates can't be bypassed.

## [0.0.2] — baseline

- First recorded version.
