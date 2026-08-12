# SNAKE.EXE — Cyber Snake

A polished, self-contained HTML5 Canvas Snake game with a neon/cyber aesthetic.  
No build step, no dependencies — open `index.html` directly in any modern browser.

---

## How to Play

| Input | Action |
|---|---|
| `↑ ↓ ← →` or `W A S D` | Move snake |
| `Space` or `P` | Pause / Resume |
| `R` or `Enter` | Restart (from pause or game-over) |
| Swipe / Tap (touch) | Change direction or start/resume |

**Goal:** Eat the magenta orb to grow. Avoid walls and your own tail.

---

## Features

- **Neon cyber aesthetic** — dark background, glowing cyan snake, pulsing magenta/gold food, scanline overlay
- **Responsive & HiDPI** — canvas scales to any viewport; crisp on Retina/4K displays
- **Fixed-timestep loop** — smooth, consistent game speed regardless of frame rate
- **Level progression** — speed increases every 5 food items eaten
- **Score & high score** — persisted to `localStorage` across sessions
- **Particle burst** — colour particles explode when food is eaten
- **Screen shake** — brief shake feedback on eating food
- **Snake eyes** — head segment has animated eyes that follow direction
- **Touch / swipe controls** — full mobile support; tap overlays to interact

---

## Setup

No installation required.

### Run locally

```bash
# Python 3
python3 -m http.server 8000
# Then open http://localhost:8000
```

### Deploy to GitHub Pages

1. Push this repository to GitHub.
2. Go to **Settings → Pages → Source**, select `main` branch and `/ (root)`.
3. Your game will be live at `https://<username>.github.io/<repo>/`.

---

## File Structure

```
html5-snake/
├── index.html   ← everything (HTML + CSS + JS, self-contained)
├── README.md    ← you are here
├── .gitignore   ← excludes editor/os noise
└── PLAN.md      ← implementation plan (reference)
```

---

## Technical Notes

- Single `<canvas>` element with HiDPI (`devicePixelRatio`) scaling
- Game logic runs on a fixed update step (`~145 ms` at level 1, down to `55 ms` at max level) decoupled from rendering via `requestAnimationFrame`
- Collision uses a 2D occupancy grid for O(1) food spawning on empty cells
- No external CDN, framework, or package manager
