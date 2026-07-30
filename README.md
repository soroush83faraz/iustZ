# IUSTZ — Ranking Core

**▶ [Play it in your browser](https://soroush83faraz.github.io/iustZ/)** — the C++ game compiled unmodified to WebAssembly with Emscripten.

IUSTZ is a text-based post-apocalyptic RPG written in C++ as a group university project at IUST.
Worlds are colliding, monsters and hostile humans from corrupt universes are invading the realm,
and you — alone or with up to three friends in hot-seat co-op — are the empire's last hope.

## Gameplay

- **Party of 1–4 warriors** (local hot-seat multiplayer): each player creates a character
  with a name and gender, receives 1000 G from the king, and picks one **permanent weapon**
  — Katana, Blaster, Kratos Blades, MiniGun, Mjolnir or Rocket Launcher — plus two Whey
  Proteins to start.
- **Three difficulties**: Casual, Challenger, Nightmare.
- **Random encounters**: the game loop alternates (randomly, weighted by difficulty and
  level) between battles and shop visits.
- **Turn-based combat** against two enemy races:
  - **Zombies** — raw stats scaled by formulas of the party's level
    (e.g. zombie HP = 20·level^(4/3) + 50).
  - **Human enemies** — carry their own weapons and usable items, actually use them
    against you (they'll chug an Energy Drink when low on stamina), and drop their whole
    inventory as **loot** when killed.
- Each turn a warrior can **Fight** (pick a weapon — every weapon has a damage value and a
  stamina cost, and damage scales +10% per character level), **use an inventory item**, or
  **save and quit**. The enemy strikes back up to twice per round at random living party
  members, with a full damage-breakdown combat log.
- **Progression**: a kill awards the killer +70 G and +150 XP (allies get +30 G / +40 XP),
  levels follow an XP curve (`level = ⌊√(XP/10 + 81/4) − 0.5⌋ − 3`), level-ups grant bonus
  HP and stamina, and every warrior's kill count is tracked.
- **Items & shop**: randomly stocked shops sell cold weapons (Katana, Kratos Blades,
  Spear…), hot weapons (Blaster, MiniGun, Rocket Launcher), throwables (Batarang, Grenade,
  Shuriken) and usables (Egg, Whey Protein, Energy Drink, XP Potion). Buying a new
  permanent weapon replaces your old one.
- **Slot-based save/load**: JSON save files (vendored [nlohmann/json](https://github.com/nlohmann/json))
  under `saves/`, with labels, timestamps, schema versioning (v3), migration of legacy
  saves and corrupt-file detection.

Under the hood the enemies use a small Model/View/Controller split (`EnemyModel` /
`EnemyView` / `EnemyController`), items live in a class hierarchy under `Weapon` and
`UseableItems`, and enemies are produced by an `EnemyFactory` scaled to party level and size.

## Build and run (native)

Requires a **C++17** compiler (uses `<filesystem>` — g++ 9+ / recent MSVC / clang). Works on
Windows and Linux (screen clearing picks `cls`/`clear` per platform).

```bash
# CMake
cmake -S . -B build
cmake --build build
./build/iustz_game

# or a single g++ command
g++ -std=c++17 -O2 -Iexternal -Isrc -Isrc/Headers src/*.cpp src/Headers/*.cpp -o iustz_game
./iustz_game
```

## WebAssembly build

The browser demo in [`docs/`](docs/) was produced with [Emscripten](https://emscripten.org)
(no source changes needed):

```bash
em++ -std=c++17 -O2 -fwasm-exceptions -Iexternal -Isrc -Isrc/Headers \
     src/The_main.cpp src/SaveSystem.cpp src/Headers/*.cpp \
     -sENVIRONMENT=web -sEXIT_RUNTIME=1 -sALLOW_MEMORY_GROWTH=1 \
     -o docs/index.js
```

`docs/index.html` is a small dark-themed wrapper: stdout streams into an on-page console
and stdin comes through the browser's prompt dialogs. Serve the folder with any static
server (`python -m http.server`) or just use the [live demo](https://soroush83faraz.github.io/iustZ/).

## Project layout

```text
.
├── src/                  # Current playable game
│   ├── The_main.cpp      # Entry point and game loop
│   ├── SaveSystem.*      # JSON slot save/load
│   ├── Headers/          # Characters, enemies, weapons, items, shop, console UI
│   └── data/             # Legacy text-file user records from earlier versions
├── external/nlohmann/    # Vendored JSON library
├── archive/              # The project's evolution, kept intact:
│   ├── APfirstproject/   #   first version (AP course project)
│   ├── Improved/         #   second iteration
│   └── experiments/      #   early prototypes
├── docs/
│   ├── reports/          # Course reports (PDF)
│   └── index.html/js/wasm  # Browser (WebAssembly) build
└── CMakeLists.txt
```

The game grew across three generations — `APfirstproject` → `Improved` → the current
`src/` tree — and the branch history (character classes, shop, items, save system, UI
rework) is preserved as it happened.

## Credits

Group project — built together with [Saeed Geshani](https://github.com/SaeedGeshani),
[Pouria Golsorkhi](https://github.com/PouriaGolsorkhi) and
[Hamidreza Bayat](https://github.com/Hamidrezabayatdev); we pair-programmed, so commit
attribution doesn't reflect individual contributions.
Original repo: <https://github.com/SaeedGeshani/iustZ>.

## License

MIT License. See [LICENSE](LICENSE).
