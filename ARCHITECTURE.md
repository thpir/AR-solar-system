# Architecture

A static, component-based A-Frame project visualizing the solar system. No build step, no framework, no bundler — only A-Frame, native HTML, CSS, and ES modules.

## Goals

- **Clean separation** of data, behavior, and presentation.
- **Composable** A-Frame components that can be reused outside this scene.
- **Production-ready** as a static site — deployable to any static host.
- **Extensible** — new planets, moons, UI, or scenes can be added without touching unrelated code.

## Folder layout

```
AR-plugin/
├── index.html                  Entry HTML — A-Frame scene + script tags
├── .gitignore
├── ARCHITECTURE.md             This document
├── public/
│   └── assets/
│       ├── textures/           Image textures (planet maps, skyboxes)
│       └── models/             glTF / OBJ models
└── src/
    ├── css/
    │   └── main.css            UI overlay + page styles
    └── js/
        ├── main.js             Entry module — imports register all components
        ├── config/
        │   ├── planets.js      Data: sun + 8 planets (radius, distance, speed, color)
        │   └── settings.js     Global tunables (timeScale, showOrbits, …)
        ├── components/         A-Frame custom components (one per file)
        │   ├── orbit.js        Circular motion around the parent's origin
        │   ├── self-rotation.js  Spin on a local axis
        │   └── solar-system.js Builds sun + planets from config at scene load
        ├── systems/            A-Frame systems (global state across components)
        └── utils/
            └── math-utils.js   Pure helpers (deg2rad, clamp, …)
```

## Layered responsibilities

The project is split into four layers. Each layer only depends on layers below it.

```
┌──────────────────────────────────────────────────────────┐
│  index.html / main.css / #ui                             │  Presentation
├──────────────────────────────────────────────────────────┤
│  components/solar-system.js                              │  Composition
│      builds the scene from config                        │
├──────────────────────────────────────────────────────────┤
│  components/orbit.js, self-rotation.js                   │  Behavior
│      reusable A-Frame components                         │
├──────────────────────────────────────────────────────────┤
│  config/planets.js, config/settings.js, utils/           │  Data + helpers
└──────────────────────────────────────────────────────────┘
```

- **Data** is plain JavaScript objects, no logic.
- **Behavior** components are generic and reusable — `orbit` doesn't know about planets.
- **Composition** reads data and instantiates entities with behavior components attached.
- **Presentation** is the HTML shell, the camera rig, and the CSS overlay.

## Runtime flow

1. The browser loads `index.html`.
2. A-Frame is loaded from the CDN. It registers all built-in components.
3. `src/js/main.js` is loaded as an ES module. Its imports execute, and each behavior file calls `AFRAME.registerComponent(...)`.
4. A-Frame parses `<a-scene>` and encounters the root entity `<a-entity solar-system>`.
5. The `solar-system` component's `init()` runs:
   - Creates the sun entity (sphere + light + `self-rotation`).
   - Iterates `PLANETS` and creates an orbiter entity (`orbit`) containing a planet sphere (`self-rotation`).
   - Optionally creates flat orbit rings.
6. Every frame, A-Frame calls `tick(time, dt)` on each `orbit` and `self-rotation` instance, advancing positions and rotations.

## Custom components

Each component lives in its own file under `src/js/components/` and follows the standard A-Frame shape:

```js
AFRAME.registerComponent('name', {
  schema: { /* typed parameters */ },
  init() { /* called once when attached */ },
  tick(time, deltaMs) { /* called per frame */ },
});
```

Components are attached via HTML attributes or `setAttribute`:

```html
<a-entity orbit="distance: 8; speed: 1"></a-entity>
```

```js
el.setAttribute('orbit', { distance: 8, speed: 1 });
```

### Existing components

| Component       | Purpose                                  | Schema                              |
| --------------- | ---------------------------------------- | ----------------------------------- |
| `orbit`         | Moves entity in a circle around (0,0,0) of its parent | `distance`, `speed`, `angle`        |
| `self-rotation` | Rotates entity on a local axis           | `speed`, `axis` (vec3)              |
| `solar-system`  | Reads config and builds the full scene   | (no schema — it's a builder)        |

## Configuration

`src/js/config/planets.js` defines the dataset. Each planet is an object — adding one is a one-line change:

```js
{ name: 'pluto', radius: 0.2, distance: 30, orbitSpeed: 0.10, rotationSpeed: 0.8, color: '#c8b6a6' }
```

`src/js/config/settings.js` holds simulation-wide flags such as `timeScale` (multiplier on all orbital speeds) and `showOrbits` (whether to draw orbit rings). Components import from these files; nothing is hard-coded.

## Extending the project

### Add a new planet
Add an entry to `PLANETS` in `src/js/config/planets.js`. No code change.

### Add real textures
1. Drop image files in `public/assets/textures/` (e.g. `earth.jpg`).
2. Declare them in `<a-assets>` inside `index.html`:
   ```html
   <img id="earth-tex" src="public/assets/textures/earth.jpg" />
   ```
3. Add a `texture` field on the planet config and use `material="src: #earth-tex"` instead of `color` in `solar-system.js`.

### Add moons
Inside the planet loop in `solar-system.js`, append a child entity with its own `orbit` component. Because `orbit` is relative to its parent, a moon orbiting Earth is just an entity with `orbit` nested inside the Earth entity.

### Add a UI control (e.g. time-scale slider)
1. Add the HTML control inside `#ui` in `index.html`.
2. Create `src/js/components/ui-controller.js` that listens to the input and mutates `SETTINGS.timeScale` (or dispatches an event).
3. Import it from `main.js`.

For state shared across many components, prefer an A-Frame **system** in `src/js/systems/` (`AFRAME.registerSystem`) over mutating a config object — systems are the idiomatic A-Frame place for global runtime state.

### Add a second scene
Create another HTML file (e.g. `lab.html`) at the project root. Reuse the same components — only the `<a-scene>` markup changes.

## Running locally

ES modules require HTTP, not `file://`. From the project root:

```bash
python3 -m http.server 8000
# or
npx serve .
```

Open `http://localhost:8000`.

## Deploying to production

The project is fully static. Deploy the entire folder as-is to:

- **Netlify / Vercel** — drag-and-drop or connect the repo, no build command needed.
- **GitHub Pages** — push to a `gh-pages` branch or enable Pages on `main`.
- **Any static host / CDN / S3 + CloudFront** — copy the files.

For production, consider:

- Pinning the A-Frame version in `index.html` (already done: `1.5.0`).
- Self-hosting `aframe.min.js` under `public/` if you need offline support or stricter CSP.
- Compressing textures and using `.ktx2` / `.basis` formats for large scenes.

## Conventions

- One A-Frame component per file. The filename matches the registered component name.
- Component files don't import each other — they only consume `AFRAME` and config/utils.
- Configuration is data only; never put functions in config files.
- Keep `main.js` as a flat list of imports — it's the registration manifest.
- Use `tick(time, deltaMs)` and multiply by `deltaMs / 1000` so behavior is frame-rate independent.
