# Project context

## Original brief

> A VR-visualization of the Solar-system using A-Frame

## Required reading

**Always read [ARCHITECTURE.md](ARCHITECTURE.md) before making changes.** It documents the layered structure (data → behavior → composition → presentation), the custom-component conventions, and the recipes for the most common extensions. New code must follow those conventions.

## Hard constraints

- A-Frame, native HTML, CSS, and vanilla JavaScript only.
- No bundlers, no frameworks, no TypeScript, no npm dependencies in the runtime.
- ES modules are fine — they're native JS.
- Static deployment must keep working: anything added has to run on a plain static host with no build step.

## Conventions

- One A-Frame component per file under `src/js/components/`. Filename matches the registered component name.
- Behavior components stay generic and reusable; they never import from `config/`.
- The `solar-system` component is the composition layer — it reads config and builds entities.
- Configuration files in `src/js/config/` are data only, no functions.
- `main.js` is a flat list of imports that registers components — keep it that way.
- Use `tick(time, deltaMs)` with `deltaMs / 1000` for frame-rate-independent motion.
- Global runtime state belongs in an A-Frame system (`src/js/systems/`), not in mutated config objects.

## Running

ES modules need HTTP. From project root: `python3 -m http.server 8000`, then open `http://localhost:8000`.
