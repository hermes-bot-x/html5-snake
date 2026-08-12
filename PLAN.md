# HTML5 Snake Game — Implementation Plan

## Project Overview

Build a polished, self-contained HTML5 Canvas Snake game suitable for GitHub Pages. The project will have no build step and will run directly from `index.html`.

## Visual Design

- Neon/cyber aesthetic with a deep dark background.
- Cyan/glowing snake, magenta/gold food, subtle grid, scanlines, soft particles, and screen-shake feedback.
- Responsive 16:9-ish game frame with HUD and overlay cards.
- Clear user-facing controls and polished first-load presentation.

## Game Mechanics

- Grid-based Snake movement with a fixed-timestep loop driven by `requestAnimationFrame`.
- Food spawning on empty cells only.
- Snake grows after eating food.
- Score increases per food.
- High score persists via `localStorage`.
- Speed increases gradually as score rises.
- Wall collision and self collision trigger game over.
- First screen/menu, playing state, pause state, and game-over state.

## Controls

- Keyboard:
  - Arrow keys or WASD: direction.
  - Space or P: start/pause/resume.
  - R or Enter: restart from menu/game over.
- Touch/pointer:
  - Swipe to change direction.
  - Tap overlay/canvas to start or resume.

## Technical Approach

- Single `index.html` with inline HTML/CSS/JavaScript.
- `README.md` with concise project and usage notes.
- `.gitignore` with editor/system noise.
- HiDPI-aware canvas scaling.
- Fixed update timestep separated from rendering.
- Pure functions/helpers where practical for direction, collision, food placement, and state transitions.
- No dependencies, no package manager, no framework.

## Verification

- Parse/check HTML locally.
- Serve with `python3 -m http.server` and fetch locally.
- Confirm the page contains the game canvas, title, controls, and game loop.
- Push to GitHub and enable GitHub Pages from `main` branch root.
- Poll the GitHub Pages URL until it returns HTTP 200 and contains the expected title/canvas.
