# JUDGE

JUDGE (Judgment Under Dynamic Gameplay Events) replaces the vanilla death score with a data-driven progression: a volatile **Life Score** earned by playing well and lost by dying, taking avoidable damage or acting dishonourably; a permanent **Judge Level** bought with that score at a Tribunal Stone, which unlocks dimensions and key blocks; and **Fractured Composure**, a stacking penalty for dying too often. Forge 1.20.1, both sides.

Needs [Camafy](https://github.com/Camawama/Camafy) 0.1.89 or later (below 0.2). GPL-3.0.

## Install

The jar and Camafy's into `mods` on the server and every client. Client config: `config/judgemod-client.toml`. The rules are a datapack file (below); there is no server config.

## How it plays

- **Life Score** goes up for killing monsters, exploring, sleeping, trading, curing villagers, winning raids and earning advancements, and down for dying, avoidable damage (falls, drowning, lava) and dishonour (killing villagers, pets or golems). It resets to 0 on death; the death screen shows the final score. Consecutive actions build a **combo** (a positive combo adds its length, a negative one costs the square of its length; a combo stops at 1000, the score at the ends of a 32-bit integer).
- **Judge Level** is bought with Life Score at a **Tribunal Stone** (stone bricks, amethyst, a book, a gold ingot). Right-click it to see your level, score and the next level's cost. Levels gate dimensions (the Nether at 15, the End at 35 by default), blocks (the enchanting table, the anvil, ...) and the use of items (a lead, a shield, a name tag, ...).
- **Fractured Composure**: three deaths in five minutes stack a penalty multiplier on dishonour and mistakes; it decays with time alive, or is cleansed at a Tribunal Stone with score or a **Purification Offering**.
- **Threshold tiers** give potion effects at a score (Luck at 1000, debuffs below a negative threshold); only the strongest tier per effect applies.
- **HUD**: green numbers for good actions, red for mistakes, the combo multiplier beside them. Spectators, creative players and fake players earn and lose nothing and are never gated.

## Commands

`/judge` needs operator level 2, or the permission node `judgemod.command.judge` from a permissions mod (LuckPerms, through Camafy's `Permissions`).

| Command | What it does |
|---|---|
| `/judge get <player> score\|level\|composure` | Shows a stat. |
| `/judge get <player> history [page]` | The action log, ten a page, newest first. |
| `/judge set <player> score\|level\|composure <amount>` | Sets a stat. |
| `/judge add <player> score <amount>` | Changes the score by an amount. |
| `/judge reset <player>` | Resets score, composure and combos (level and history stay). |

## Configuration

`config/judgemod-client.toml`: `displayPersistentScore`, `displayPersistentLevel` (the permanent HUD numbers), `displayActionPopups`, and the position and scale of the score, the level and the popups.

### The rules (datapack)

Everything else is `data/judgemod/judge_rules/default.json`; a datapack with a file of that name replaces the defaults. Every value is clamped to a sane minimum at load, so a bad file cannot crash the server. All timing (cooldowns, caps, combos, the death window) runs on game time.

- `level_cost`: `Cost = B + A * Level + Q * Level^2`.
- `fractured_composure`: `window_minutes` (5), `trigger_deaths` (3), `max_stacks`, `dishonor_multiplier_per_stack`, `mistake_multiplier_per_stack`, `decay_minutes_per_stack`.
- `survive_interval_minutes` (10): how often `survive_time` fires while a player stays alive.
- `dimension_gates`, `block_interaction_gates`, `block_break_gates`, `item_use_gates`: a map of id to the level required (an item in `item_use_gates` can't be used, on a block or an entity either, below its level). Dimensions take Camafy's grammar (an id, `multiworld:*`, `type:<dimension type>`, `kind:<overworld|nether|end>`), so a Multiworld copy of the Nether is gated as the Nether; the defaults are `kind:nether` 15 and `kind:end` 35.
- `action_rules`: `trigger` (`kill_mob`, `hit_entity`, `break_block`, `sleep`, `enter_dimension`, `advancement_task|goal|challenge`, `trade_villager`, `loot_chest`, `loot_village_chest`, `survive_time`, `cure_villager`, `win_raid`), `target` (an entity or block id or tag: `#judgemod:animals`, `#minecraft:job_site_blocks`), `delta`, `cap` and `cap_duration_minutes`, `cooldown_seconds`, `combo_window_seconds`, `ignore_spawners`, `exclusive` (no later rule for the same trigger is tried; rules run in file order), `condition` (`player_food_full`, `is_tamed`, `in_village`). `enter_dimension` counts the vanilla three by kind; `loot_chest` counts only naturally generated, still-unopened loot containers.
- `mistake_rules`: `damage_type` (a tag such as `#minecraft:is_fall`, preferred, since mods replace vanilla's damage with their own types; one type; or a legacy id), `id`, `base_penalty`, `per_heart_penalty`, `cooldown_seconds`. The first matching rule applies; damage with an attacker, or within five seconds of a hit from a player or mob, is never a mistake.
- `threshold_tiers`: `threshold`, `effect`, `amplifier`, `is_negative` (applies at or below the threshold; defaults to true for a negative one).

```json
{
  "level_cost": { "B": 100, "A": 25, "Q": 6 },
  "fractured_composure": { "window_minutes": 5, "trigger_deaths": 3, "max_stacks": 3,
    "dishonor_multiplier_per_stack": 0.75, "mistake_multiplier_per_stack": 0.35, "decay_minutes_per_stack": 2 },
  "dimension_gates": { "kind:nether": 15, "kind:end": 35 },
  "block_interaction_gates": { "minecraft:enchanting_table": 12 },
  "block_break_gates": { "minecraft:obsidian": 15 },
  "action_rules": [
    { "id": "kill_zombie", "trigger": "kill_mob", "target": "minecraft:zombie", "delta": 5, "cap": 50,
      "combo_window_seconds": 5, "ignore_spawners": true }
  ],
  "mistake_rules": [
    { "id": "fall", "damage_type": "#minecraft:is_fall", "base_penalty": 5, "per_heart_penalty": 12 }
  ],
  "threshold_tiers": [
    { "threshold": 1000, "effect": "minecraft:luck", "amplifier": 1, "is_negative": false }
  ]
}
```

## For developers

A capability `IJudgeData` on the player (`JudgeLevel` and the history persist across death, `LifeScore` resets), server-authoritative and synced to the client on login, respawn and every change. Tribunal packets are checked on the server (a menu must be open on a real stone in reach). `AUDIT.md` holds the code audit the 0.0.3 fixes answered.

## Building

Java 17, Forge 1.20.1: `./gradlew build` after Camafy's `./gradlew publishToMavenLocal`; the jar lands in `build/libs`.

## Licence

GPL-3.0.
