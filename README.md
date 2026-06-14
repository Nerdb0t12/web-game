# Neon Drift: Synthwave Runner

Welcome to **Neon Drift: Synthwave Runner**, a fast-paced, visually stunning endless dodge-and-survival game built with HTML5 Canvas, Vanilla CSS, and JavaScript. 

Immerse yourself in a retro-futuristic cyberpunk grid, dodge obstacles, collect energy cores, and push your reflexes to the limit as the speed increases!

## Features
- **Stunning Aesthetics**: Retro-synthwave color palettes, glowing neon grids, parallax speed lines, particle explosions, and smooth screen-shake impact effects.
- **Audio Experience**: 8-bit sound effects generated programmatically via the browser's Web Audio API (no external asset dependencies!).
- **Dynamic Gameplay**: Scaling difficulty, obstacle spawning, shield and slow-motion power-ups, and an interactive high-score system.
- **Responsive Controls**: Play using Arrow keys, WASD, mouse, or touch controls.

## How to Play
1. **Move**: Use the **Left/Right Arrow keys** (or **A/D**) to slide your ship across lanes. You can also click/tap on the left/right halves of the screen.
2. **Dodge**: Avoid oncoming red neon obstacles.
3. **Collect**: Pick up blue glowing **Energy Cores** to score points and green **Shield Power-ups** for temporary invulnerability.
4. **Survive**: The longer you survive, the faster the game speed scales!

## Project Structure
- `index.html`: Web layout, menus, HUD overlay, and canvas setup.
- `style.css`: Premium aesthetics including dark-mode theme, Google Fonts typography, glowing animations, glassmorphic panels, and page layout.
- `game.js`: Core canvas render loop, collision detection, game physics, control handlers, particle systems, and audio engines.

## Local Development
Since this project uses vanilla HTML, CSS, and JS, you can run it by:
1. Opening `index.html` directly in your browser.
2. Or running a local development server (e.g., using VS Code Live Server, or running `npx serve` / `python -m http.server`).

## Deployment
This repository is configured with a GitHub Actions workflow `.github/workflows/deploy.yml` to automatically deploy the game to **GitHub Pages** whenever you push to the `main` branch.
