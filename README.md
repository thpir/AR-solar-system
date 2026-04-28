# Solar System — A-Frame

[![License: MIT](https://img.shields.io/badge/license-MIT-purple.svg)](https://opensource.org/licenses/MIT)

An experimental VR visualization of the solar system, built with [A-Frame](https://aframe.io). The sun and eight planets revolve and rotate, Saturn carries a textured ring, and the camera can be flown through the scene with the keyboard or on-screen buttons.

Pure A-Frame, native HTML, CSS, and vanilla JavaScript — no bundler, no framework, no build step.

![screenshot](/screenshots/desktop_view.png)

## Run locally

ES modules require HTTP, so a static server is needed. From the project root:

```bash
python3 -m http.server 8000
# or
npx serve .
```

Open <http://localhost:8000>.

## Controls

- **WASD / arrow keys** — move the camera (forward, left, backward, right)
- **Mouse drag** — look around
- **On-screen buttons** — Forward, Back, Left, Right, Up, Down (touch-friendly)

## Project layout

```
.
├── index.html                  Scene markup, asset registration, UI overlay
├── ARCHITECTURE.md             Layered architecture, conventions, recipes
├── CLAUDE.md                   Brief and constraints for AI assistants
├── public/assets/textures/     Planet & ring texture maps
└── src/
    ├── css/main.css            UI styles
    └── js/
        ├── main.js             Component registration manifest
        ├── config/             Data: planets, settings (no logic)
        ├── components/         A-Frame custom components (one per file)
        ├── systems/            (reserved for AFRAME.registerSystem)
        └── utils/              Pure helpers
```

The custom A-Frame components are:

| Component       | Purpose                                                    |
| --------------- | ---------------------------------------------------------- |
| `orbit`         | Circular motion around the parent's origin                 |
| `self-rotation` | Spin on a local axis                                       |
| `radial-ring`   | Flat ring with radial UV mapping (for textured rings)      |
| `rig-controls`  | Drives the camera rig from on-screen movement buttons      |
| `solar-system`  | Reads the planet config and builds the scene at load       |

## Adding content

- **Another planet** — add an entry to `PLANETS` in [src/js/config/planets.js](src/js/config/planets.js).
- **A new texture** — drop the file in [public/assets/textures/](public/assets/textures/), declare it in `<a-assets>` in [index.html](index.html), set `texture: '#tex-...'` on the planet config.
- **New behavior (moons, click-to-focus, …)** — add a file under `src/js/components/`, import it from [src/js/main.js](src/js/main.js).

For details on the layered structure and extension recipes, see [ARCHITECTURE.md](ARCHITECTURE.md).

## Deploying

The project is fully static — deploy the entire folder as-is to any static host (Netlify, Vercel, GitHub Pages, S3 + CloudFront, …). No build command needed.

## Tech

- [A-Frame 1.5.0](https://aframe.io) (loaded from CDN)
- Native HTML, CSS, ES modules — no npm runtime dependencies


<br/>
<a href="https://www.buymeacoffee.com/thpir" target="_blank"><img src="https://cdn.buymeacoffee.com/buttons/v2/default-yellow.png" alt="Buy Me A Coffee" style="height: 60px !important;width: 217px !important;" ></a>