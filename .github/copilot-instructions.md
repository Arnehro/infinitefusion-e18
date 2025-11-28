# GitHub Copilot / AI Agent Guidance — Pokémon Infinite Fusion (installer)

## Quick orientation ✅
- This repository contains a **distribution/installer** of an RPG Maker-based game (RPG Maker XP / RGSS1-like). The main binary that runs the game is `Game.exe` and the runtime expects `Data/Scripts.rxdata` as the compiled script bundle (see `Game.ini`).
- Primary data and assets live under `Data/` and `Graphics/`, `Audio/` and `Fonts/`.
- This packaged repo contains *compiled* game data (.rxdata and .dat files). Raw script sources (plain `.rb` files) are not present — they are compiled into `Data/Scripts.rxdata`.

## Big picture architecture 🔍
- Engine: RGSS (the project uses `Library=RGSS104E.dll` in `Game.ini`) and is structured like a typical RPG Maker project: game logic in Scripts (Ruby/RGSS), maps and events in `Data/Map*.rxdata`, and assets in `Graphics/`, `Audio/`.
- Data flow: high-level 'definitions' are stored as `.dat`, `.rxdata`, or `.json` files (e.g., `items.dat`, `dex.json`), then consumed at runtime by compiled Ruby scripts. Some generated JSON lives in `Data/pokedex/` (`all_entries.json`, `dex.json`) and `generated_entries.json`.
- Build/pack: `Data/compiler.rb` contains data parsing/encoding utilities and error handling used to generate binary data or provide debugging: it implements CSV parsing helpers and a SerialRecord enc/dec system.

## Where to make changes — and what to avoid ⚠️
- For local experimentation, you can modify and test the runtime by changing files in `Data/` (assets, JSON, .dat) and re-run `Game.exe` or use `launch-wine.sh` under Wine. However: the packaged `Scripts.rxdata` is compiled - do NOT attempt to modify `.rxdata` files directly for functional changes.
- CONTRIBUTING rule: see `README.md` — PRs that change RPG Maker files outside `Data/Scripts` are usually refused. Instead:
  - Prefer changes to the source repository with the raw `Data/Scripts` (the developer-friendly repo contains script sources, not this installer). Edit the Ruby files there and create a PR against the `develop` branch.
  - If you are adding content (assets, JSON, .dat), be mindful of size and processing steps.

## Runtime / Developer workflows 🛠️
- Run locally (Windows): double-click `Game.exe`.
- Run locally (Linux/macOS): install Wine/Whiskey, then run `launch-wine.sh` (script calls `wine InfiniteFusion.exe`).
- Android: JoiPlay (for testing game performance on Android).
- Debugging: `Data/compiler.rb` provides exception logging (check `errorlog.txt`). On exception, the script prints helpful messages and a stack trace (useful for diagnosing script errors). Key helpers: `pbPrintException`, `pbGetExceptionMessage`, `FileLineData`.

## Patterns & conventions specific to this project 🧭
- Data files:
  - Map files: `Data/Map###.rxdata` (maps are compiled; avoid PRs that directly edit these unless necessary and approved).
  - PBS-like data in `Data/*.dat` (e.g., `items.dat`, `moves.dat`, `evolutions.dat`): they are CSV-like with parser helpers in `compiler.rb` (`csvfield!`, `csvPosInt!`, `csvBoolean!`, etc.).
  - Pokedex: JSON entries under `Data/pokedex/*.json` (example: `dex.json`, `all_entries.json`). Use these files when updating Pokedex content.
- Key binary/script bundles: `Data/Scripts.rxdata` (compiled Ruby code), `Scripts.rxdata` variations (e.g., `Copy - Scripts.rxdata`). `EditorScripts.rxdata` (editor support).
- Keybindings / engine config: `Data/keybindings.mkxp1` (MKXP keybinding format, likely binary).

## Editing and testing scripts — practical advice 💡
- If a task requires script changes, locate a source repo or the project branch with uncompiled `Data/Scripts` Ruby files. You can:
  - Fork & clone `https://github.com/infinitefusion/infinitefusion-e18` (work on `develop` branch).
  - Edit the plain Ruby script files under `Data/Scripts` (or use the RPG Maker editor's Script Editor).
  - Re-export the scripts as `Scripts.rxdata` and provide a PR to `develop`.
- If you only have the installer package (this repo), use tools to inspect `Scripts.rxdata` for context but do not submit changes that alter `Map*.rxdata`/assets.
- To inspect/derive logic from compiled scripts: use an RGSS script extractor/decompiler (open-source tools exist) to inspect Ruby files when source isn't present. This helps understand function names and call flow, but changes should be made in the source repo.

## Logs and debugging examples (from `Data/compiler.rb`) 🔧
- When an exception occurs in-game, the helper `pbPrintException` logs details to `errorlog.txt`. The logged message includes: exception class, message, and trimmed stack trace. When reproducing errors locally:
  - Run `Game.exe` and reproduce the crash.
  - Inspect `errorlog.txt` at the repo root or the `RTP`-specific path if defined.
  - Use `FileLineData` context (File and line or section) provided by `compiler.rb` to locate which `.dat` line or script area caused the issue.

## Integration points & external dependencies 🔗
- External runtime: `RGSS104E.dll` (Windows library used by the engine). `Game.ini` references this.
- Portability: MKXP keybindings exist (`keybindings.mkxp1`). Wine launch script for Linux/macOS is available (`launch-wine.sh`). Android via JoiPlay.
- Third-party services: The repository includes references to Showdown, Pokecommunity, local rate-limiting (logs under `Data/`), and external tools (e.g., JSON updates to `pokedex/`). If integrating with external services, run tests locally and double-check rate-limit logging.

## PR & review guidance for AI agents 🧾
- Keep PRs focused: one feature / one bug fix per PR; use `develop` as the base branch.
- Avoid changes to compiled map/asset `.rxdata` files unless explicitly requested by maintainers.
- When proposing script changes, provide a brief summary, exact `Data/Scripts` files changed, and a short test plan that reproduces the behavior (e.g., steps to reproduce a bug and how the change fixes it).
- Provide side-by-side data changes (e.g., sample `dex.json` or `items.dat`) where appropriate and include unit-like checks (manual reproduction steps or small playthrough instructions).

---
If anything is unclear or you want a more thorough, targeted section (e.g., a walkthrough for extracting `Scripts.rxdata` with specific tools, or patterns for editing `items.dat`/`dex.json`), tell me which area to expand and I’ll iterate. 🙌
