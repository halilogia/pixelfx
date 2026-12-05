# Tasks

Working checklist for `pixelfx`. Completed work is kept for context; open items are ordered by priority.
Status source of truth: this file for intent, `CHANGELOG.md` for shipped releases.

## Now — Core Docs compliance

- [x] Add `ARCHITECTURE.md` with layers, core modules, data flow and directory layout.
- [x] Add `ROADMAP.md` with shipped phases and candidate work.
- [x] Add `CHANGELOG.md` in Keep a Changelog format with `Unreleased`, `0.3.0` and `0.1.0`.
- [x] Add `KNOWLEDGE.md` with invariants, gotchas, lessons and conventions.
- [x] Add `TASKS.md` (this file).
- [x] Add `AGENTS.md` with roles, rules and verification commands.
- [x] Add `DESIGN.md` with token frontmatter and UI guidance.
- [x] Link the Core Docs from `README.md`, including `DESIGN.md`.
- [ ] Verify every Core Doc is at or below 200 lines.
- [ ] Verify every internal link resolves to a real file.

## Next — Documentation depth

- [ ] Add engine import recipes for Godot, Unity, GameMaker, Defold, LÖVE and Bevy, using the real
      `meta.pixelfx` fields (`fps`, `loop`, `columns`, `pivot`, `act`).
- [ ] Add a "which effect should I use" decision table to the catalog.
- [ ] Document the optional ffmpeg requirement for GIF and MP4 output.
- [ ] Document how to consume the library from GitHub without a build step.
- [ ] Add a short troubleshooting section for blank renders, missing effects and stale registries.

## Next — Quality and CI

- [ ] Keep `node tools/check.mjs` green on every push.
- [ ] Add a reference subset of effects to a visual regression check.
- [ ] Record a performance baseline for the heaviest simulated effects.
- [ ] Confirm `node tools/index.mjs` leaves a clean diff after regeneration.
- [ ] Confirm `node tools/build-gallery.mjs` produces a working `dist/gallery`.

## Backlog — Library

- [ ] Add new effects only where a category has a visible gap; update `categories.js` if a category is added.
- [ ] Extend acted moves by composing existing effects with `chain.js` rather than duplicating them.
- [ ] Audit body-anchored effects after rig changes so `src` pixel mapping still follows poses.
- [ ] Review palette ramps for accessibility and contrast at 1× scale.
- [ ] Add more stock poses to `poses.js` only when a move needs them.

## Backlog — Packaging and ecosystem

- [ ] Add an optional TypeScript declaration file for the public core API.
- [ ] Publish an npm release path in addition to GitHub installs.
- [ ] Add per-effect deep links and shareable option presets to the gallery.
- [ ] Add reduced-motion and keyboard-navigation passes to the gallery.
- [ ] Keep `.claude-plugin/plugin.json` version in sync with `package.json`.

## Done — 0.3.0

- [x] Act data, pose tracks, hit freezes, shake, push and target reaction.
- [x] `createAct` runtime and `tools/act.mjs` strips, videos and acted sheets.
- [x] 3D skeleton rig with pose-to-standing-body pixel mapping.
- [x] `chain.js` and twelve whole moves in `src/fx/moves/`.
- [x] Gallery playback, palette, seed, mirror, backdrop and character controls.
- [x] Sprite sheet `meta.pixelfx.act` timing export.
- [x] GitHub Pages build and deploy workflow.

## Done — foundation

- [x] Core runtime: math, color, particles, shapes, simulation, painter, fonts, frames, composite.
- [x] Effect library across 21 categories, with generated registry and catalog.
- [x] Pure and simulated effect contracts, seeded randomness, palette resampling.
- [x] CLI tooling: `new`, `render`, `check`, `list`, `compare`, `montage`, `sheets`, `index`, `serve`,
      `build-gallery`.
- [x] `docs/AUTHORING.md` contract, drawing API and quality bar.
- [x] Claude Code skill, plugin manifests and marketplace metadata.
- [x] MIT license and `NOTICE.md` third-party credits.

## Definition of done

A task is done when:

1. The change is in the smallest responsible file and does not exceed the 200-line doc limit where it applies.
2. `node tools/check.mjs` passes for touched effects.
3. The affected effect has been rendered and looked at, not just type-checked.
4. Generated files were regenerated with `node tools/index.mjs` when effects or categories changed.
5. `CHANGELOG.md` has an entry for user-visible changes.
6. `ROADMAP.md` and this file reflect the new state.
