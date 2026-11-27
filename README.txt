SKILL POINT REWARDS 1.0.0  (Enshrouded Mod Loader - Lua)
=========================================================

What it does
  Lets you choose how many skill points you get for:
    - destroying a shroud root       (game default 1, 60 roots)
    - completing an elixir well      (game default 3, 18 wells)
    - each character level           (game default 2)
  Each setting can be left at the game's value. Nothing else is changed.

Requirements
  Enshrouded Mod Loader (EML): dbghelp.dll from
  https://github.com/brabb3l/kfc-parser/releases
  Copy it next to enshrouded.exe (or the server's .exe). It runs by itself when
  the game or server starts.

Who decides
  Skill points are counted by whoever runs the world: your own game in solo or
  when you host, or the server on a dedicated server. The mod only works in
  worlds that run it. Players should use the same config.txt as the server/host
  so their skill tree shows the right number of points.

BEFORE FIRST USE - BACK UP YOUR CHARACTER SAVE

INSTALL - SOLO, OR HOSTING A CO-OP WORLD
  1. Extract the zip into the game's mods folder, so you have:
       ...\steamapps\common\Enshrouded\mods\skill-point-rewards\mod.json
     (not mods\skill-point-rewards\skill-point-rewards\)
  2. Edit config.txt (see below).
  3. Start the game.
  Friends who join your world should install the mod too, with the same config.txt.

INSTALL - DEDICATED SERVER
  1. Stop the server.
  2. Extract the zip into the server's mods folder, so you have:
       <server root>\mods\skill-point-rewards\mod.json
  3. Edit config.txt, then start the server.
  4. Each player installs the mod in their own game, with the same config.txt.

Settings (config.txt)
  enabled                true/false
  shroudRootSkillPoints  points per shroud root, 0-255; -1 = game value (1)
  elixirWellSkillPoints  points per elixir well, 0-255; -1 = game value (3)
  skillPointsPerLevel    points per level, 0-255;      -1 = game value (2)

  Example - double everything:
    shroudRootSkillPoints=2
    elixirWellSkillPoints=6
    skillPointsPerLevel=4

Already-finished roots and wells
  The game adds up your skill points from the roots and wells you have done, so
  a new value also counts for the ones you finished before. Changing a setting
  or uninstalling changes your total. If you lower a value below what you have
  already spent, reset your skills in game first.

Together with Free Skill Unlocks
  Both mods can change the skill points per level. If Free Skill Unlocks sets
  it (its skillPointsPerLevel above 0), this mod leaves that value alone and
  says so in the log. The root and well settings still apply.

CHECK IT WORKED
  Open the newest file in the "logs" folder next to the game or server .exe and
  look for:
    [Skill Point Rewards] v1.0.0 on client: shroud roots 1 -> 2 x60 | elixir wells 3 -> 6 x18 | ...
  ("on server" on a dedicated server.) A WARNING line means a game update
  changed the data and the mod may need updating.

UNINSTALLING
  Delete the skill-point-rewards folder. Your skill points go back to the game's
  values. If you have spent more points than that, reset your skills in game
  while the mod is still installed.

Credits
  Enshrouded Mod Loader (EML) / kfc-parser by brabb3l - required, not included.
  Auto Loot Plus by Dellemann - the settings reader and helper functions follow its
  code patterns. MIT License (the licence names the author as "cw"); the licence
  text is in "licences\MIT LICENSE.txt".
