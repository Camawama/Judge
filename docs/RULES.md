# JUDGE rules

The rules are in `data/judgemod/judge_rules/default.json` inside the jar. A datapack with a file of the same name replaces them all. A file with another name in that folder is added to them. `/reload` applies changes.

## Settings

| Field | What it does |
|---|---|
| `level_cost` | price of the next level: `B + A * level + Q * level^2` |
| `fractured_composure.window_minutes`, `trigger_deaths` | how many deaths in how many minutes start it |
| `fractured_composure.max_stacks` | the most stacks a player can have |
| `fractured_composure.dishonor_multiplier_per_stack` | how much more bad actions cost per stack |
| `fractured_composure.mistake_multiplier_per_stack` | how much more avoidable damage costs per stack |
| `fractured_composure.decay_minutes_per_stack` | minutes alive that remove one stack |
| `survive_interval_minutes` | how often `survive_time` fires while a player stays alive |

## Gates

Each gate maps an ID to the Judge Level it needs.

| Field | Blocks |
|---|---|
| `dimension_gates` | entering a dimension |
| `block_interaction_gates` | right-clicking a block |
| `block_break_gates` | breaking a block |
| `item_use_gates` | using an item in the air, on a block or on an entity |

A dimension can be an ID, a pattern such as `multiworld:*`, `type:<dimension type>`, or `kind:overworld`, `kind:nether` or `kind:end`. Use the `kind:` form to include extra worlds that copy the Nether or the End.

## Action rules

`action_rules` is a list. Rules run in the order of the file.

| Field | What it does |
|---|---|
| `id` | name of the rule in the history |
| `trigger` | what starts it, see below |
| `target` | an entity or block ID, a tag such as `#judgemod:animals`, or `any` |
| `delta` | score gained or lost |
| `cap`, `cap_duration_minutes` | how many times the rule counts within that time. Set both |
| `cooldown_seconds` | time until the rule counts again |
| `combo_window_seconds` | time to repeat the action and keep the combo. 0 means no combo |
| `ignore_spawners` | ignores mobs from spawners |
| `exclusive` | skips later rules for the same action |
| `condition` | `player_food_full`, `is_tamed` or `in_village` |

Triggers: `kill_mob`, `hit_entity`, `break_block`, `sleep`, `enter_dimension`, `advancement_task`, `advancement_goal`, `advancement_challenge`, `trade_villager`, `loot_chest`, `loot_village_chest`, `survive_time`, `cure_villager`, `win_raid`.

`loot_chest` and `loot_village_chest` only count generated chests that nobody has opened yet.

## Mistake rules

`mistake_rules` lists the damage that costs score. The first rule that matches counts. Damage caused by another player or a mob never counts.

| Field | What it does |
|---|---|
| `damage_type` | a tag such as `#minecraft:is_fall`, a damage type, or an old name such as `lava`. Tags also catch damage types from other mods |
| `id` | name of the rule in the history |
| `base_penalty` | score lost each time |
| `per_heart_penalty` | extra score lost per heart of damage |
| `cooldown_seconds` | time until the rule counts again |

## Threshold tiers

`threshold_tiers` gives effects for a score. If several tiers give the same effect, the strongest one applies.

| Field | What it does |
|---|---|
| `threshold` | the score |
| `effect`, `amplifier` | the effect and its strength |
| `is_negative` | `true` applies the effect at or below the score. Default: `true` for thresholds below 0 |

## Example

```json
{
  "level_cost": { "B": 100, "A": 25, "Q": 6 },
  "dimension_gates": { "kind:nether": 15, "kind:end": 35 },
  "block_interaction_gates": { "minecraft:enchanting_table": 12 },
  "action_rules": [
    { "id": "kill_zombie", "trigger": "kill_mob", "target": "minecraft:zombie", "delta": 5,
      "cap": 50, "cap_duration_minutes": 10, "combo_window_seconds": 5, "ignore_spawners": true }
  ],
  "mistake_rules": [
    { "id": "fall", "damage_type": "#minecraft:is_fall", "base_penalty": 5, "per_heart_penalty": 12 }
  ],
  "threshold_tiers": [
    { "threshold": 1000, "effect": "minecraft:luck", "amplifier": 1 }
  ]
}
```
