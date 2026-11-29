# Skill Point Rewards

**Version 1.0.0** · Enshrouded Mod Loader (Lua) · Download: [skill-point-rewards-1.0.0.zip](skill-point-rewards-1.0.0.zip)
(or from [Releases](https://github.com/MicDrop7/Enshrouded-Skill-Point-Rewards/releases/tag/v1.0.0))

## What it does

Choose how many skill points you get from each of the game's three sources:

| Source | Game value | In Enshrouded 1.0 |
|---|---|---|
| Destroying a shroud root | 1 point | 60 roots |
| Completing an elixir well | 3 points | 18 wells |
| Each character level | 2 points | levels 2 to 50 |

Set each one from 0 to 255, or leave it at the game's value. With everything doubled, a fully explored level 50
character has **424** skill points instead of **212**. It changes nothing else.

**Retroactive.** The game adds up your skill points from the roots and wells you have finished, so a new value also
counts for the ones you did before you installed the mod.

### Who decides

Skill points are counted by whoever runs the world: your own game in solo or when you host, or the server on a
dedicated server. The mod only works in worlds that run it. Players should use the same `config.txt` as the server or
host, so their skill tree shows the same total.

## Requirements

**Enshrouded Mod Loader (EML)**: `dbghelp.dll` from <https://github.com/brabb3l/kfc-parser/releases>

Copy it next to `enshrouded.exe` (or the server's `.exe`). It runs by itself when the game or server starts.

## Installation

> **Before first use, back up your character save.**

The same zip is for players and dedicated servers.

### Solo, or hosting a co-op world

1. Extract the zip into the game's `mods` folder, so you have:
   ```
   ...\steamapps\common\Enshrouded\mods\skill-point-rewards\mod.json
   ```
   (not `mods\skill-point-rewards\skill-point-rewards\`)
2. Edit `config.txt` (see Settings), then start the game.

Friends who join your world should install the mod too, with the same `config.txt`.

### Dedicated server

1. Stop the server.
2. Extract the zip into the server's `mods` folder, so you have:
   ```
   <server root>\mods\skill-point-rewards\mod.json
   ```
3. Edit `config.txt`, then start the server. EML patches the game data on startup.
4. Each player installs the mod in their own game, with the same `config.txt`.

## Settings (`config.txt`)

| Setting | Meaning |
|---|---|
| `enabled` | `true` / `false` |
| `shroudRootSkillPoints` | points per shroud root, 0 to 255; `-1` = game value (1) |
| `elixirWellSkillPoints` | points per elixir well, 0 to 255; `-1` = game value (3) |
| `skillPointsPerLevel` | points per level, 0 to 255; `-1` = game value (2) |

All three are `-1` in the download, so nothing changes until you set them. Double everything:

```
shroudRootSkillPoints=2
elixirWellSkillPoints=6
skillPointsPerLevel=4
```

If you lower a value below what you have already spent, reset your skills in game first.

### Together with Free Skill Unlocks

Both mods can change the skill points per level. If [Free Skill Unlocks](https://github.com/MicDrop7/Enshrouded-Free-Skill-Unlocks)
sets it (its `skillPointsPerLevel` above 0), this mod leaves that value alone and says so in the log. The root and well
settings still apply.

## Check it worked

Open the newest file in the `logs` folder next to the game or server `.exe` and look for:

```
[Skill Point Rewards] v1.0.0 on client: shroud roots 1 -> 2 x60 | elixir wells 3 -> 6 x18 | per level 2 -> 4 | entries changed=78/78 failed=0
```

("on server" on a dedicated server.) A `WARNING` line means a game update changed the data and the mod may need
updating.

## Uninstalling

Delete the `skill-point-rewards` folder. Your skill points go back to the game's values. If you have spent more
points than that, reset your skills in game while the mod is still installed.

## Credits

- Enshrouded Mod Loader (EML) / kfc-parser by brabb3l: required, not included.
- Auto Loot Plus by Dellemann: the settings reader and helper functions follow its code patterns. MIT License (the
  licence names the author as "cw"); the licence text is in `licences\MIT LICENSE.txt` in the zip.

---

More Enshrouded mods by MicDrop7: [Smart Workshop](https://github.com/MicDrop7/Enshrouded-Smart-Workshop) · [Survivor Crafting Anywhere](https://github.com/MicDrop7/Enshrouded-Survivor-Crafting-Anywhere) · [Quick Stack Area](https://github.com/MicDrop7/Enshrouded-Quick-Stack-Area) · [Free Skill Unlocks](https://github.com/MicDrop7/Enshrouded-Free-Skill-Unlocks) · [More Flame Altars](https://github.com/MicDrop7/Enshrouded-More-Flame-Altars) · [Move Full Chests](https://github.com/MicDrop7/Enshrouded-Move-Full-Chests).
