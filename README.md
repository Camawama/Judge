# JUDGE

JUDGE (Judgment Under Dynamic Gameplay Events) is a Forge mod for Minecraft 1.20.1 that turns the death score into a reputation. Play well to earn score, spend it on levels, and use the levels to unlock dimensions, blocks and items.

## Features

- Your **Life Score** goes up when you kill monsters, survive, sleep, trade, cure villagers, win raids and earn advancements.
- It goes down when you take avoidable damage, such as falls or lava, and when you kill villagers, pets or golems.
- When you die, the death screen shows your Life Score and you start again at 0.
- Repeat an action quickly to build a combo. It makes good actions worth more and bad ones cost more.
- Your **Judge Level** is permanent. You buy it with Life Score at a Tribunal Stone.
- Levels unlock dimensions, blocks and items. By default the Nether needs level 15 and the End level 35.
- Three deaths in five minutes give you **Fractured Composure**. It makes mistakes cost more and fades while you stay alive.
- A high score gives good effects such as Luck. A low score gives bad ones.
- A datapack can change every rule.

## Installation

JUDGE needs Forge 47.4 or later and [Camafy](https://github.com/CamaCraft/Camafy) 0.1.89 or later. Put both jars in the `mods` folder of the server and of every client, in the same versions.

## How to play

Craft a Tribunal Stone from stone bricks, amethyst shards, a book and a gold ingot. Right-click it to see your score, your level and the price of the next level.

You can also remove a stack of Fractured Composure there. It costs score, or a Purification Offering if your score is too low. Make the offering from a honey bottle, gold nuggets and amethyst shards.

Players in creative or spectator mode and players in a minigame match are not judged.

## Commands

All of them need operator level 2 or the permission `judgemod.command.judge`.

| Command | What it does |
|---|---|
| `/judge get <player> score\|level\|composure` | shows a value |
| `/judge get <player> history [page]` | lists the player's actions, newest first |
| `/judge set <player> score\|level\|composure <amount>` | sets a value |
| `/judge add <player> score <amount>` | adds to the score |
| `/judge reset <player>` | resets score and composure. The level stays |

## Configuration

`config/judgemod-client.toml` has the position and size of the score, the level and the pop-ups. You can also keep score and level on screen all the time.

The rules come from a datapack file. [docs/RULES.md](docs/RULES.md) lists every field.

## Building

You need Java 17. Run `./gradlew publishToMavenLocal` in Camafy first, then `./gradlew build` here. The jar is in `build/libs`.

## License

GPL-3.0, see [LICENSE.txt](LICENSE.txt).
