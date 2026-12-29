# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

Browser Tetris in vanilla JavaScript, HTML5 Canvas and CSS. There is no `package.json`, build step, linter or test suite; keep it dependency-free unless asked otherwise. UI text and `README.md` are in Spanish (HUD labels such as SCORE, LINES, LEVEL and NEXT are in English).

## Running

Open `index.html` directly (`start index.html` on Windows), or serve the folder statically:

```bash
python -m http.server 8000   # or: npx serve .
```

Changes are verified by playing in the browser.

## Architecture

All game logic is in `game.js`, loaded as a plain script (not a module) that calls `init()` on load. `index.html` provides the DOM nodes it looks up by id.

- **State** is a set of module-level `let` variables (`board`, `current`, `next`, `score`, `paused`, `gameOver`, `dropInterval`, `animId`, ...). `init()` resets all of them and doubles as the restart handler, so any new state must be reset there.
- **Color index is the piece identity.** A piece type (1–7) indexes both `PIECES` and `COLORS`, and is also the value stored in the shape matrix cells and in `board` (`0` = empty). Adding or reordering pieces means keeping `PIECES` and `COLORS` aligned and updating the hardcoded `7` in `randomPiece()`.
- **`collide(shape, x, y)` is the single validity check** used by movement, rotation (wall kicks in `tryRotate`), gravity, the ghost piece and game-over detection in `spawn()`.
- **Piece lifecycle:** `lockPiece()` → `merge()` → `clearLines()` → `spawn()`. It is reached from three places: gravity in `loop()`, `softDrop()` and `hardDrop()`.
- **Two drivers mutate state:** the `requestAnimationFrame` loop and the `keydown` handler. Drawing happens only in `loop()` (plus `drawNext()` on spawn).
- **One overlay** (`#overlay`) serves both pause and game over, with its title and text set by `togglePause()` and `endGame()`.

## Coupled values

- The `#board` canvas `width`/`height` in `index.html` must equal `COLS × BLOCK` and `ROWS × BLOCK`.
- `drawNext()` has its own cell size (`NB = 30`) and assumes a 4×4 grid matching the 120×120 `#next-canvas`.
- The controls are listed in `keydown` (`game.js`), the side panel (`index.html`) and `README.md`.
- `README.md` also documents the scoring table, speed formula and tunable constants; update it when those change.
