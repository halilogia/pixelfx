# Changelog

All notable changes to this project are documented here.
Format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/); versioning follows
[Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added

- Core Docs set: `ARCHITECTURE.md`, `ROADMAP.md`, `CHANGELOG.md`, `KNOWLEDGE.md`, `TASKS.md`, `AGENTS.md`,
  `DESIGN.md`.
- `DESIGN.md` records the gallery's real tokens: black canvas, square corners, Patch Pixel display type,
  Funnel Sans text and Red Hat Mono labels.

### Changed

- `README.md` links to the Core Docs, including `DESIGN.md`.

## [0.3.0] - 2026-10-31

"give the effects a body that performs them"

### Added

- `act` data on character effects: pose keys with easing, hit windows, freeze, shake, push and target reaction.
- `createAct` for playing an effect with the stock character and a target, including automatic freeze on contact.
- `src/core/rig.js`: fixed-length 3D skeleton solver rendered to pixels, with per-pixel mapping back to the
  standing body for body-anchored effects.
- `src/core/poses.js` and the shared pose vocabulary (`READY`, guard, wind-up, follow-through).
- `src/core/chain.js`: compose several effects into one move with per-cue start time, cut-off, position and flip.
- Twelve whole moves in `src/fx/moves/`, from wind-up to recovery.
- `tools/act.mjs`: 12 fps act strips, MP4 output and fully acted sprite sheets.
- Act timing in sprite sheet metadata (`meta.pixelfx.act`: windup, recovery, hits with `t` and `freeze`, poses).
- Gallery controls for playback, backdrop, palette, seed, mirror and character visibility.
- `skeleton(pose)` and `posedParts(pose)` for using the character rig outside an act.

### Changed

- Character effects now describe what the body does around the effect.
- Sprite sheets remain effect-only by default; `tools/act.mjs --sheet` bakes the character in when wanted.
- Effect ids are unchanged, so existing integrations keep working.

## [0.1.0]

Initial public release. The exact date is not recorded in this repository's history.

### Added

- Zero-dependency ES module runtime in `src/core`.
- Two-buffer frames: `color` for pixels and `light` for additive glow, composited to RGBA.
- Pure effects (`draw(p, t, o)`) and simulated effects (`create(o)` with `update`/`draw`).
- Seeded randomness, deterministic output and palette ramps with resampling.
- The initial effect library across fire, explosions, water, ice, lightning, sci-fi, melee, impacts,
  projectiles, spawn and death, arcane, holy, shadow, status, nature, weather, UI, pickups, transitions and
  critters.
- `createFrame`, `clearFrame`, `createFx`, `composite`, `Painter`, particle systems and shape helpers.
- CLI tooling: `new`, `render`, `check`, `list`, `sheets`, `index`, `serve`, `build-gallery`, `compare`,
  `montage`.
- Sprite sheet export as transparent PNG plus Aseprite-style JSON with frame rects, durations and pivot.
- Static gallery and GitHub Pages workflow.
- `pixelfx` Claude Code skill and plugin manifests.
- MIT license, `NOTICE.md`, and authoring guide in `docs/AUTHORING.md`.

Repository history: <https://github.com/patch-gg/pixelfx/commits/main>.
