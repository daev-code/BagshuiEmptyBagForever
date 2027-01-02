# AGENTS.md - BagshuiEmptyBagForever

Companion addon for [BagshuiOFC](https://octowow.st/git/nubolfogef/BagshuiOFC), the Forever port of Bagshui. What it does for players (clicks, behaviour) is in `README.md`; this file covers internals and how to work on it.

Files: `BagshuiEmptyBagForever.toc`, `BagshuiEmptyBagForever.lua`, `README.md` (user docs), this file.

## How it hooks into Bagshui

- Wraps three `Bagshui.prototypes.Inventory` methods:
  - `PopulateToolbarAndMainMenuItems`: inserts the toolbar/menu item after Restack.
  - `InitUi`: takes over bag-bar clicks while waiting for a bag; disarms when the window
    closes.
  - `UpdateToolbar`: keeps the button's enabled/lit state in sync.
- Installed between Bagshui's `ADDON_LOADED` and `PLAYER_LOGIN` (when it builds its
  windows).
- Works with the folder names `BagshuiOFC` and `Bagshui` (before the port was renamed). Both use the
  global `Bagshui`; only the icon path differs. They are `OptionalDeps`, and a missing one is reported at login.
- Moves are queued about 0.15 s apart (Bagshui's restack pace).

## Environment

- Client: WoW Forever (Interface 16001), Lua 5.1, with a Forever port of Bagshui.
- The file switches to `Bagshui.environment._G` with `setfenv`. In Bagshui's port that is a
  private table with the 1.12 functions, `this`, `event` and `arg1`. Keep writing 1.12-style
  Lua 5.0 code (`table.getn`, no `#`), so fixes can be moved to and from the 1.12 version, and
  create frames with the plain `CreateFrame` so their scripts get those globals.
- The 1.12 version lives in its own repo,
  [BagshuiEmptyBag](https://github.com/daev-code/BagshuiEmptyBag). A fix that applies to both
  goes in both.

## Working copy vs repo

Edit the files in this repo, not the game's copy. To test, copy the changed files into the
game's `Interface\AddOns\BagshuiEmptyBagForever` folder and `/reload` in game. Before copying, check
that the game's copy still matches the last commit (for example by comparing hashes), so you
don't overwrite changes made there; if it doesn't, ask first.

The game folder's location is in your local, private instructions. If it isn't there, ask
for it. Never write it into this repo (it's public).

## Rules

- Never edit the addon this extends (the Forever port of `Bagshui`). Everything goes in this
  companion addon.
- UI conventions: prefer buttons and settings over slash commands (slash commands only as
  show/hide/toggle shortcuts); muted, darkened status colours.
- Nothing here needs network access; go easy on external APIs.

## Pre-commit checklist

1. Update `README.md` for any user-visible change (settings, clicks, behaviour) and this file
   for internals (hooks, stored values, timing). Don't repeat one in the other.
2. Keep the header comment in the `.lua` in sync with what the code does.
3. There are no automated tests: verify in game (`/reload`, and a full relog when
   SavedVariables or the `.toc` changed). Say in the report what wasn't tested.
4. Copy the changed files into the game folder and test there, then commit code and docs
   together.
5. Don't commit scratch notes, logs or downloaded third-party files. The repo is public:
   keep personal details (names, local paths, account or character names) out of files and
   commit messages, and don't name the specific client, launcher, server or realm this is
   played on. Say "WoW Forever" and link the repo of the addon being extended instead.
6. Use [Conventional Commits](https://www.conventionalcommits.org/) for commit messages
   and PR titles (`feat:`, `fix:`, `docs:`, `refactor:`, `chore:`). See `CONTRIBUTING.md`.
7. Before pushing a change players will notice, bump `## Version:` in the `.toc` once
   per push: minor (1.1.0 -> 1.2.0) when there's a `feat:`, patch (1.1.0 -> 1.1.1) for fixes
   only. Docs-only and other changes players don't notice don't need a bump.
