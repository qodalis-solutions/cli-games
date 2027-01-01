# Change Log

This document records all notable changes to the Qodalis CLI game plugins
(`@qodalis/cli-2048`, `-minesweeper`, `-snake`, `-tetris`, `-wordle`, `-sudoku`,
`-connect-four`, `-hangman`, `-fifteen-puzzle`, `-mastermind`).
This project adheres to [Semantic Versioning](https://semver.org/); every game shares one version.

## v3.7.0

The games follow the look of Qodalis CLI 3.7. Game rules, commands, flags and key bindings are unchanged, and every game still loads in a 3.1 to 3.6 host (`@qodalis/cli-core` stays a peer dependency `^3.1.0`; the one 3.7 call is made only when the host has it).

- **Hint lines** on the game screens (and the game-over boxes) use the 3.7 form: lower-case keys, ` · ` between the entries, dim, for example `wasd/arrows slide · u undo · esc quit`.
- **Messages:** `fifteen` reports a bad board size as `✘ message` with a `→` hint line through `context.view.error` when the host has it (3.7), and through `writeError` otherwise. The medal emoji are gone from the high scores of 2048, Snake and Tetris, and Sudoku's notes indicator is `● notes on` / `○ notes off`. Glyphs that belong to a board (mines, pieces, pegs) stay.
- **Colours** that read on both the new dark `default` and the new `light` palette: ordinary text (HUD labels, scores, letters, titles) now uses the terminal's own foreground instead of bright white; the tile and piece colours of the boards are unchanged.

## v3.6.1

This version has no changes of its own. It is released so every Qodalis package keeps one version, together with the other Qodalis packages at 3.6.1.

## v3.6.0

This version has no changes of its own. It is released so every Qodalis package keeps one version, together with the other Qodalis packages at 3.6.0.

## v3.5.0

This version has no changes of its own. It is released so every Qodalis package keeps one version, together with the other Qodalis packages at 3.5.0.

## v3.4.0

This version has no changes of its own. It is released so every Qodalis package keeps one version, together with the other Qodalis packages at 3.4.0.

## v3.3.0

This version has no changes of its own. It is released so every Qodalis package keeps one version, together with the `logs-seq` plugin for the Node and Python servers (the server's logs go to Seq, and the Console's Logs page and `admin logs` read their history from there) and a fix in the Docker plugin of the servers, which no longer lists a compose folder a second time as a `down` stack when its file already runs as a project of another name.

## v3.2.0

This version has no changes of its own. It is released so every Qodalis package keeps one version, together with a setup wizard for Plugin store plugins in the servers and Qodalis Console.

## v3.1.1

This version has no changes of its own. It is released so every Qodalis package keeps one version, together with a Node server fix for a crash in the secrets routes.

## v3.1.0

Version aligned with the Qodalis packages; no change in the games. `@qodalis/cli-core` is a peer dependency on `^3.1.0`.

## v3.0.0

### Built for Qodalis CLI 3

- All ten games are built for Qodalis CLI 3 (plugin API 3): each module declares `apiVersion: 3`, each `package.json` carries `"qodalis": { "apiVersion": 3, "category": "games" }`, and the commands require `@qodalis/cli-core` `>=3.0.0 <4.0.0`. The CLI 3 engine refuses plugins built for CLI 2.
- `@qodalis/cli-core` `^3.0.0` is the peer dependency now. CLI 2 hosts stay on 2.4.x.
- The commands, options and saved scores are unchanged; the help lists them under the Games category.

## v2.4.3

### New games

- **Connect Four** (`@qodalis/cli-connect-four`, command `connect-four`, aliases `connect4`, `c4`): play against the computer on a 7x6 board. Choose a column with the arrow keys and drop with Enter, or press 1-7; swipe and tap on touch screens. The computer wins when it can, blocks your four and otherwise searches with minimax and alpha-beta pruning (`connect-four easy|medium|hard`). Wins, losses, draws and streaks are saved (`connect-four stats`, `connect-four reset`).
- **15-puzzle** (`@qodalis/cli-fifteen-puzzle`, command `fifteen`, aliases `fifteen-puzzle`, `15puzzle`): slide the tiles back in order with the arrow keys, WASD or swipes. Every shuffle can be solved; `--size=3` to `5`. Moves and time are counted, and the best of each per size is saved (`fifteen scores`, `fifteen reset`).
- **Hangman** (`@qodalis/cli-hangman`, command `hangman`): guess a word from a built-in list of 180 English words with its category as a hint, by typing letters or picking them on the on-screen alphabet with the arrow keys and Enter. Six misses complete the gallows. Games, wins and the current and best streak are saved (`hangman stats`, `hangman reset`).
- **Mastermind** (`@qodalis/cli-mastermind`, command `mastermind`): break a code of 4 colours from 6 (repeats allowed) in 10 guesses, with exact and partial feedback. Type digits 1-6, or pick slots and colours with the arrow keys or swipes. Games, wins and the fewest guesses are saved (`mastermind stats`, `mastermind reset`).
- All four fit a 40-column terminal and are translated into the ten languages of the other games.

### Fixes

- **Minesweeper** and **Sudoku**: best times survive a reload again. They were saved to the terminal's shared state instead of the game's own, so `minesweeper scores` and `sudoku scores` came back empty after the page was reloaded.

## v2.4.2

### The games moved to their own repository

- The six game plugins now live in [qodalis-solutions/cli-games](https://github.com/qodalis-solutions/cli-games), moved from [web-cli](https://github.com/qodalis-solutions/web-cli) with their history. The npm package names, module exports and commands are unchanged, so nothing changes for consumers.
- `@qodalis/cli-core` is a peer dependency (`^2.4.1`): the games use the core your terminal already has instead of pinning one.
- Built with tsup as before (CJS, ESM, type declarations and the IIFE bundle at `dist/umd/index.global.js` for `pkg add <game>`), tested on Karma ChromeHeadless.

Versions up to 2.4.1 were released from web-cli; see its [CHANGELOG](https://github.com/qodalis-solutions/web-cli/blob/main/CHANGELOG.md).
