# NEON OVERDRIVE — NEXT GEN

<p align="center"><img src="assets/banner.svg" alt="NEON OVERDRIVE — NEXT GEN" width="100%"></p>
<p align="center"><strong>A neon arcade platformer for modern browsers.</strong><br>Precision movement · Neon worlds · Final-zone boss</p>
<p align="center">
<img src="https://img.shields.io/badge/Platform-Web-00E5FF?style=for-the-badge&logo=html5&logoColor=white" alt="Web">
<img src="https://img.shields.io/badge/Renderer-Canvas%202D-7C4DFF?style=for-the-badge" alt="Canvas 2D">
<img src="https://img.shields.io/badge/Language-JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" alt="JavaScript">
</p>

---

## ⚡ About the Project

**NEON OVERDRIVE — NEXT GEN** is a browser-based arcade platformer built around responsive movement, precision jumping, collectible energy orbs, hazardous terrain, and a ten-zone progression system.

The game uses a custom Canvas 2D renderer and a lightweight JavaScript codebase. It is designed to run directly in a modern browser, with keyboard controls on desktop and on-screen touch controls on supported mobile layouts.

The project is created by **Taha Hesaraki**.

## 🎮 Gameplay at a Glance

| Element | Description |
|---|---|
| World progression | 10 sequential zones |
| Rendering | HTML Canvas 2D |
| Player movement | Horizontal movement and precision jumping |
| Collectibles | Pickups that increase the coin counter |
| Obstacles | Hazard collisions can end the current run |
| Final challenge | A boss encounter in Zone 10 |
| Progress | Coins, unlocked zone, and cleared zones are saved locally |
| Input | Keyboard and mobile touch controls |

### Core Features

- **Ten-zone campaign** — progress through a sequence of increasingly varied platform layouts.
- **Precision platforming** — run, jump, land on platforms, and avoid hazards.
- **Collectible system** — gather pickups during a run and keep the coin total in local save data.
- **Final-zone encounter** — reach the final zone and face its boss challenge.
- **Responsive Canvas** — the game canvas adapts to the available screen width and uses a capped device-pixel ratio for rendering.
- **Desktop and mobile input** — use keyboard controls or the on-screen directional and jump buttons.
- **Local progression** — unlocked and cleared zones are stored in the browser using local storage.
- **Standalone release** — bundle the game into a single HTML file for easier distribution.

## 🕹️ Controls

| Action | Keyboard | Touch |
|---|---|---|
| Move left | `A` or `←` | Left button |
| Move right | `D` or `→` | Right button |
| Jump | `Space`, `W`, or `↑` | Jump button |
| Pause | `Escape` or `P` | Not currently mapped to an on-screen button |

**Tip:** On desktop, release and press movement keys as needed to control your position before jumping.

## 🏁 Progression & Saving

- The campaign contains **10 zones**.
- The first available zone is loaded from the local save; a new save starts at Zone 01.
- Clearing a zone unlocks the next zone, up to Zone 10.
- Collected coins are added to the saved total.
- Save data is kept in the browser's `localStorage`; it is local to that browser and device, not a cloud account.
- Clearing browser site data or using a different browser/device may reset or separate progress.

## 🧩 Project Structure

```text
NEON-OVERDRIVE/
├── assets/
│   ├── banner.svg
│   └── css/
│       └── game.css
├── src/
│   └── js/
│       ├── core/
│       │   ├── config.js
│       │   ├── input.js
│       │   └── save.js
│       ├── render/
│       │   └── renderer.js
│       ├── world/
│       │   └── level.js
│       └── main.js
├── docs/
├── tools/
│   ├── check.mjs
│   └── build.mjs
├── release/
├── index.html
└── package.json
```

### Codebase Map

| Path | Responsibility |
|---|---|
| `src/js/main.js` | Game startup, animation loop, player updates, collisions, zone progression, and UI state |
| `src/js/core/config.js` | Canvas dimensions, zone count, save key, and shared color constants |
| `src/js/core/input.js` | Keyboard and pointer-based touch input |
| `src/js/core/save.js` | Loading and persisting local progress |
| `src/js/world/level.js` | Platform, hazard, pickup, goal, and final-zone boss layout generation |
| `src/js/render/renderer.js` | Canvas drawing for the world, player, hazards, pickups, and progress indicator |
| `assets/css/game.css` | Layout, visual styling, overlays, buttons, and responsive presentation |
| `tools/check.mjs` | JavaScript syntax validation for source and tooling files |
| `tools/build.mjs` | Bundles the game and produces the standalone HTML release |

## 🚀 Run the Game

### Option 1 — Open the source version

1. Download or clone this repository.
2. Open `index.html` in a modern browser.
3. Start a run from the title screen.

The source version uses browser JavaScript modules. If your browser restricts local module loading from a `file://` URL, serve the repository through a local static HTTP server instead.

### Option 2 — Run with a local server

With Python installed, run this command from the repository root:

```bash
python -m http.server 8000
```

Then open:

```text
http://localhost:8000
```

### Option 3 — Build the standalone release

The build process uses Node.js and the project's development dependency, esbuild.

```bash
npm install
npm run check
npm run build
```

The build creates:

- `release/game.bundle.js` — bundled and minified JavaScript.
- `release/NEON_OVERDRIVE_NEXT_GEN.html` — standalone HTML containing the bundled JavaScript and embedded stylesheet.

The standalone HTML file is intended for distribution and can be opened without the source folder structure.

## 🛠️ Development

Useful project commands:

| Command | Purpose |
|---|---|
| `npm install` | Install the development dependencies |
| `npm run check` | Run Node.js syntax checks on JavaScript source and tool files |
| `npm run build` | Generate the bundled JavaScript and standalone HTML release |

### Technical Notes

- **Language:** JavaScript (ES modules)
- **Graphics:** HTML Canvas 2D
- **Styling:** CSS
- **Build tool:** esbuild
- **Runtime storage:** Browser `localStorage`
- **Build target:** ES2020
- **External runtime service:** None required by the game logic

## 📦 Play & Source

<p align="center">
<a href="https://myket.ir/app/com.webapp.neonoverdriv.q6cc"><strong>▶ PLAY ON MYKET</strong></a>
&nbsp; · &nbsp;
<a href="https://github.com/TahaDev24/NEON-OVERDRIVE"><strong>⌘ VIEW SOURCE</strong></a>
</p>

- **Myket:** [NEON OVERDRIVE on Myket](https://myket.ir/app/com.webapp.neonoverdriv.q6cc)
- **Source code:** [TahaDev24/NEON-OVERDRIVE](https://github.com/TahaDev24/NEON-OVERDRIVE)

## 👨‍💻 Creator

**Taha Hesaraki**  
Developer and creator of NEON OVERDRIVE — NEXT GEN.

- GitHub: [@TahaDev24](https://github.com/TahaDev24)

---

<p align="center">
<strong>NEON OVERDRIVE — NEXT GEN</strong><br>
<sub>Move with precision. Keep the rhythm. Reach the exit.</sub>
</p>
