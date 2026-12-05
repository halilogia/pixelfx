# Architecture

`pixelfx` is a zero-dependency ES module library that draws pixel art effects into two pixel buffers. Every
effect is code, not an image: it can be recolored, mirrored, reseeded, played live, or exported as a sprite sheet.

- Runtime: Node 18+ (browser code uses standard ES modules and typed arrays).
- Package type: `"type": "module"`.
- Only build-time dependency: `esbuild` (gallery bundling).
- Public entry points: `pixelfx` → `src/core/index.js`, `pixelfx/fx/*` → `src/fx/*.js`,
  `pixelfx/core/*` → `src/core/*.js`.

## Layers

```
effect module (src/fx/<category>/<name>.js)
        │  exports meta + create()/draw() + optional act
        ▼
runtime (src/core/fx.js, act.js, chain.js)
        │  resolves options, steps simulation, picks time, places painter
        ▼
painter (src/core/painter.js)
        │  writes local-space pixels into a frame
        ▼
frame: { w, h, ox, oy, color: Uint32Array, light: Uint32Array }
        │  composite() blends color over background, then adds light
        ▼
RGBA bytes (Uint8ClampedArray / Buffer) → canvas, PNG, GIF, MP4, sprite sheet
```

## Core components

| Module | Responsibility |
|---|---|
| `math.js` | Deterministic math, easing, seeded RNG, noise. No `Math.random`. |
| `color.js` | RGBA-packed 32-bit colors, `hex`, `rgb`, `mix`, `scale`, `fit`, `PAL` ramps. |
| `particles.js` | Closed-form particles (`fly`, `burst`, `cycle`) for pure, scrubbable effects. |
| `shapes.js` | Reusable point paths: lightning bolts, stars, polygons, trails. |
| `sim.js` | Stateful particle, debris and light systems for simulated effects. |
| `painter.js` | Draws into `color` and `light`; handles placement, flip, rotation, dither fade. |
| `font.js` | Built-in pixel fonts and text measurement. |
| `fx.js` | `createFrame`, `clearFrame`, `createFx`, `composite`, option resolution. |
| `actor.js` | Stock 24×38 character masks and palettes used by previews and actor effects. |
| `scene.js` | Backdrop presets for previews and the gallery. |
| `act.js` | Performed effects: pose tracks, hit freezes, shake, target reaction, `createAct`. |
| `rig.js` | 3D skeleton solver and pixel renderer; maps posed pixels back to the standing body. |
| `poses.js` | Shared pose vocabulary (`READY`, guard, wind-up, follow-through). |
| `chain.js` | Composes several effects into one move with per-cue time and position. |

`src/core/index.js` re-exports the public surface. Effects import only from `../core/index.js` (or
`../../core/index.js`), never from another effect.

## Effect contract

Every effect file exports `meta`:

```js
export const meta = {
  name, desc, tags, size: [w, h], origin: [x, y],
  duration, loop, fps, bg, options: { palette, seed, ... }
};
```

Two implementations are allowed:

- **Pure**: `draw(p, t, o)` and optional `drawBack(p, t, o)`. Output is a function of `t` alone, so loops are
  seamless and any frame can be rendered independently.
- **Simulated**: `create(o)` returns `{ update(dt), draw(p), drawBack?(p) }`. State is advanced by the runtime
  in fixed sub-steps of at most 1/120 s, so physics is frame-rate independent.

Effects draw in local coordinates around their origin, face right, and use the seeded `Rng` from `o.seed`.
`o.palette` is the main dark-to-bright ramp; `fit(o.palette, n)` resamples any caller-supplied length.

## Runtime flow (`createFx`)

1. `resolveOptions(meta, o)` merges defaults with caller options and resamples ramp options to their default
   lengths.
2. The module is instantiated (`mod.create(opts)`) or used directly if it is a pure drawer.
3. `update(dt)` accumulates time and subdivides the step into `ceil(dt * 120)` simulation ticks.
4. `draw(frame, layer)` gets the frame's cached painter, places it at `(x, y)` with `flip`/`angle`, applies
   fade and `light` strength, then draws `back` and/or `front`.
5. One-shots clamp `t` at `duration`; loops use `t % duration`.
6. `stop()` starts a short fade; `done()` reports when the instance can be discarded.

`composite(frame, out, bg, lightK)` writes RGBA bytes. Over transparency, light is premultiplied into color with
alpha, which reads as additive glow on dark backgrounds.

## Acts

An effect may export `act` as plain data: `poses` (time, pose, easing), `hits` (time, freeze, shake, push,
target reaction), and `target`. `createAct` wraps the effect, evaluates poses on 12 fps holds, freezes the
timeline on contact, and draws the stock character and target around the effect.

`rig.js` solves a fixed-length 3D skeleton into pixels. Each rendered pixel records the standing-body pixel it
came from (`src`), so body-anchored effects such as frost or poison follow the character through a pose.

## Tooling pipeline

```
tools/new.mjs → tools/render.mjs → tools/check.mjs → tools/compare.mjs
              → tools/act.mjs → tools/sheets.mjs → tools/index.mjs
              → tools/build-gallery.mjs → tools/serve.mjs
```

| CLI | Purpose |
|---|---|
| `new.mjs` | Scaffold `src/fx/<category>/<name>.js` from a template. |
| `render.mjs` | Contact sheet, GIF or MP4 for one effect, a category or a glob. |
| `check.mjs` | Missing meta, out-of-canvas drawing, dirty endings, loop seams, unseeded randomness, slow frames. |
| `compare.mjs` | Drafts side by side at the same moments. |
| `act.mjs` | Act strip, video, or full acted sprite sheet. |
| `sheets.mjs` | Export every effect to `sheets/<category>/<name>.png` + `.json`. |
| `index.mjs` | Regenerate `src/fx/index.js`, `docs/CATALOG.md` and README markers. |
| `build-gallery.mjs` | Bundle the static gallery with esbuild. |
| `serve.mjs` | Local server for the live gallery. |
| `list.mjs` | Search ids, names, tags and descriptions. |
| `montage.mjs` | Grid video/GIF for READMEs and posts. |

Shared rendering, frame sampling and PNG encoding live in `tools/lib/fxlib.mjs` and `tools/lib/png.mjs`.

## Directory layout

```
src/core/          runtime (15 modules)
src/fx/            244 effects in 21 categories; categories.js + generated index.js
tools/             Node CLIs and shared lib/
gallery/           static browser gallery (HTML, CSS, app.js, fonts)
skills/pixelfx/    Claude Code skill (SKILL.md)
docs/              AUTHORING.md, CATALOG.md, README media
records/           generated render output
sheets/            generated sprite sheets
screenshots/       visual records
.github/workflows/ gallery CI (check → build → GitHub Pages)
.claude-plugin/    plugin and marketplace manifests
```

## Deployment

`.github/workflows/gallery.yml` runs `npm ci`, `node tools/check.mjs`, and `node tools/build-gallery.mjs` on
pushes to `main`, then publishes `dist/gallery` to GitHub Pages. Library consumers install from GitHub or copy
`src/core` plus the effects they need; there is no runtime install step.
