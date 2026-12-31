# AGENTS.md: OpenPac-Man

A vanilla-JS Pac-Man clone (31×28 maze). Runs in-browser only — no build, no node, no test runner.

## Execution flow

1. **`src/index.html`** loads scripts in order: `js/maze.js`, `js/game.js`, `js/render.js`, `js/main.js`.
2. **`main.js`** (`loop()`) — the render loop via `requestAnimationFrame`. Each frame: `update()` then `draw()`.
3. **`game.js`** (`update()`) — moves Pac-Man and ghosts, checks collisions, updates state (`won`/`lost`).
4. **`render.js`** (`draw()`) — clears canvas, draws walls/dots/pacman/ghosts/HUD.
5. Entry point: `main.js` calls `loop()` at line 53; `game.js` exposes `createGame`, `update`, `draw` globally so `main.js` can reference them.

## Key globals (set via `window.*` in `maze.js` and `game.js`)

| Variable | Meaning |
|---|---|
| `MAZE` | 2D numeric grid: 1=wall, 2=dot, 3=door, 0=vacuum. Do not mutate directly; copy via `createGame()`. |
| `TUNNEL_ROW` | Row index 14 — tunnel row; Pac-Man/ghosts wrap around at this row. |
| `PACMAN_START` | `{x:13, y:23}` — starting position. |
| `GHOST_STARTS` | Array of 2 ghost starts: `{x, y, kind}` — kind is `'hunter'` or `'random'`. |
| `createGame()` | Returns a new game state object. **Idempotent** — copies `MAZE` each call. |
| `update(game)` | One step of the game loop. Mutates `game` in place. |
| `draw(ctx, game, frame)` | One frame of rendering. `frame` increments each loop iteration. |

## Conventions & quirks

- **Coordinates**: `(x, y)` with `x` in `[0,27]`, `y` in `[0,30]`. Origin top-left.
- **Maze format**: `src/js/maze.js` writes the maze as 31 strings of 28 chars, parsed via `parseTile()`: `#`=wall, `.`=dot, `-`=door, ` `=empty. The map is symmetric about the vertical center (between cols 13 and 14).
- **Ghost AI**: `'hunter'` ghosts chase Pac-Man via Manhattan distance. `'random'` ghosts pick a random valid direction; if stuck (dead end), they reverse 180°.
- **Pac-Man speed** `PACMAN_SPEED = 0.125` — moves 1/8 cell per frame, so alignment to a grid cell happens every 8 frames.
- **Ghost speed** `GHOST_SPEED = 0.1` — moves 1/10 cell per frame.
- **Alignment check**: `aligned(v)` (game.js:49) returns true when `abs(v - round(v)) < 1e-3`. Movement and direction changes only happen when both `x` and `y` are aligned.
- **Door** (value 3) blocks Pac-Man but not ghosts. Located at row 12-13, cols 13-14 (the pen).
- **No build / no dev server** — just open `src/index.html` in a browser. If you edit JS files, the changes are live upon refresh.
- **Global exposure**: `window.createGame`, `window.update`, `window.draw`, `window.MAZE`, `window.TUNNEL_ROW`, `window.PACMAN_START`, `window.GHOST_STARTS` are the public API. Any script can reference them.

## Adding features / modifying

- To add a new ghost: add an entry to `GHOST_STARTS` in `maze.js` with `x`, `y`, and `kind` (`'hunter'` or `'random'`).
- To change the maze: edit the string arrays in `maze.js` `MAZE_STR`, then re-run `parseTile` logic (or just refresh the page — the maze is parsed on load).
- To change ghost AI: modify `decideGhost()` in `game.js`.
- To change dot value / score: `createGame()` counts dots (value 2) and awards 10 points each (game.js:101).

## Skills en el proyecto

Este proyecto incluye dos skills de OpenCode lock-eadas desde `Klerith/fernando-skills`:

| Skill | Descripción |
|---|---|
| `/spec` | Diseña specs siguiendo el método spec-driven. Hace preguntas de aclaración antes de proponer estructura y construye el spec sección por sección. Úsalo al comenzar una gran feature, antes de escribir código. |
| `/spec-impl` | Implementa un spec aprobado. Crea una branch git nombrada después del spec, avanza paso a paso con pausas para revisar diffs. Argumenta el nombre del spec (`NN-slug`). |

Estos skills están definidos en `skills-lock.json` y sus SKILL.md contienen el flujo completo, plantillas y reglas de estado (Draft / Aprobado / Implementado). Si planeas agregar features nuevas, considera si conviene comenzar con `/spec` para definir el spec antes de implementar.