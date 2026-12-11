# Battle Simulation in C

A turn-based battle simulation between a Human Empire and an Orc Legion, written in C with SDL2. Unit stats, heroes, creatures and research upgrades are loaded from JSON files, the battle scenario is downloaded over HTTP, and the battlefield is drawn as a grid with health bars.

## How it works

1. **Download the scenario:** libcurl fetches a scenario JSON that says how many of each unit both sides have, plus their heroes, creatures and research levels.
2. **Load game data:** unit types, heroes, creatures and research are read from the files in `JSONLAR/`. The JSON is parsed by hand with string search and `sscanf`, without a JSON library.
3. **Apply bonuses:** heroes, creatures and research levels (for example +10 / 20 / 30 % defense) modify the units' attack, defense, health and critical-hit chance.
4. **Simulate:** the armies take turns attacking, and the damage dealt to each unit type is written to `savas_sim.txt` turn by turn.
5. **Draw:** SDL2 renders both armies on a grid with unit icons, counts and health bars (SDL2_image, SDL2_ttf).

## Units

| Human Empire | Orc Legion |
| --- | --- |
| Infantry, archers, cavalry, siege machines | Orc fighters, spearmen, warg riders, trolls |

Each unit has attack, defense, health and critical-hit chance values.

## Build (Windows, MinGW)

```sh
gcc main.c -o main.exe -lmingw32 -lSDL2main -lSDL2 -lSDL2_image -lSDL2_ttf -lcurl
```

The SDL2 runtime DLLs are included in the repository. The file paths in `main.c` are absolute Windows paths from my machine; change them to point to your copy of `JSONLAR/` and `veri.json`.

## Stack

C · SDL2 · SDL2_image · SDL2_ttf · libcurl
