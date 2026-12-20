# CS2 Skin Companion

An open-source **catalogue browser and loadout planner** for Counter-Strike 2 skins, built with C++17, Qt 6 and SQLite.
Dark charcoal UI with red accents, sidebar navigation, animated skin cards and a detail/preview panel.

> ## What this app does and does not do
> | Level | Meaning | Status |
> |---|---|---|
> | **Offline preview** | Browse, preview, build CT/T loadouts, save favorites — all inside this app | ✅ Implemented |
> | **Supported integration** | Applying anything to the game, *only* via functionality Valve explicitly permits | ❌ None exists today |
> | **Unsupported modification** | Memory writes, injection, file tampering, anti-cheat evasion | ⛔ Not implemented, not accepted as contributions |
>
> The app **never touches the game process**. It makes **no claim** of Premier or Competitive compatibility.
> Items shown are not items you own. This project is not affiliated with Valve.

## Features
- Catalogue: weapon skins, knives, gloves, stickers, agents; rarity, collection, float range
- Search by weapon, skin name, rarity, collection (multi-word, case-insensitive) plus type filters
- Interactive skin cards (hover animation, favorite star), preview panel with generated or downloaded artwork
- CT and T loadouts with rule checks (agents are team-locked, stickers aren't slots), Copy CT → T
- Multiple saved loadouts and multiple favorite collections, stored in a local SQLite file
- Animated page transitions

## Honest status
| Area | State |
|---|---|
| Core library (search, loadout rules, support model) | Built and unit-tested |
| Database schemas and `build_db.py` importer | Built and tested (seed + synthetic import) |
| Qt6 UI | Written, **not yet compiled or run by the author (the CI pipeline will do the first compile)** — expect small build fixes on first compile; please open issues/PRs |
| Catalogue | Ships with a **16-item hand-written seed** (illustrative, may contain mistakes). The *complete* catalogue is loaded with the importer below |
| Artwork | Generated placeholder art by default; real images via `--images` |

## Windows download (no tools needed)
See [HOW_TO_GET_THE_APP.md](HOW_TO_GET_THE_APP.md): GitHub Actions builds the installer + portable zip with the full catalogue.

## Build
Requirements: C++17 compiler, CMake ≥ 3.21, Qt 6 (Widgets, Sql with the SQLite driver), Python 3.8+ (tools/tests only).

```bash
# Ubuntu/Debian
sudo apt install build-essential cmake qt6-base-dev libqt6sql6-sqlite
# macOS: brew install cmake qt      # Windows: Qt online installer + CMake + MSVC

python3 tools/build_db.py                 # creates data/catalog.db from the seed
cmake -S . -B build -DCMAKE_PREFIX_PATH=/path/to/Qt6   # prefix only if Qt isn't found automatically
cmake --build build -j
./build/app/cs2-companion
ctest --test-dir build                    # core + database tests
```
Core only (no Qt): `cmake -S . -B build -DCS2C_BUILD_APP=OFF`.

## Loading the complete catalogue
Download `skins.json`, `stickers.json`, `agents.json` from the open-source
[ByMykel/CSGO-API](https://github.com/ByMykel/CSGO-API) into a folder, then:
```bash
python3 tools/build_db.py --import-dir ./dump            # data only
python3 tools/build_db.py --import-dir ./dump --images   # also download preview images (large)
```
The field mapping follows that project's documented schema; if it changes, adjust `import_*` in `tools/build_db.py`.
Respect that project's and Valve's terms for data and artwork.

## Dependencies
| Dependency | Use | License |
|---|---|---|
| Qt 6 (Widgets, Sql) | UI, SQLite access | LGPLv3 / GPL / commercial |
| SQLite | storage (via Qt driver, Python stdlib for tools) | Public domain |
| Python 3 stdlib | tools & tests | PSF |

## Project layout
```
core/    Qt-free C++17 library: types, Catalog+search, Loadout rules, SupportLevel model  (unit-tested)
app/     Qt6 UI: MainWindow, SkinCard, PreviewPanel, CardGrid, Repository (SQLite), Theme
data/    schema.sql (catalogue), user_schema.sql (user data), generated catalog.db
tools/   build_db.py (seed/import), seed_skins.json
tests/   core_tests.cpp, test_db.py
docs/    ARCHITECTURE.md
```
See [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) and [CONTRIBUTING.md](CONTRIBUTING.md).

## License
MIT — see [LICENSE](LICENSE).
