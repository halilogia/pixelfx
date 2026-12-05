# Roadmap

Current release: **0.3.0** (`package.json`, `.claude-plugin/plugin.json`).
Current state: 244 effects in 21 categories, acted-out characters, sprite sheet export, live gallery, and a
Claude Code skill. See [TASKS.md](TASKS.md) for the working checklist.

## Status at a glance

| Area | State |
|---|---|
| Core runtime (`src/core`) | Shipped: frames, painter, particles, simulation, acts, rig, chain |
| Effect library (`src/fx`) | Shipped: 244 effects, 21 categories, generated registry |
| Sprite sheet export | Shipped: PNG + Aseprite-style JSON, optional acted sheets |
| Live gallery | Shipped: static gallery, GitHub Pages workflow |
| Claude Code skill | Shipped: `skills/pixelfx/SKILL.md`, plugin manifests |
| Quality gate | Shipped: `tools/check.mjs` in CI |
| Core documentation | In progress: this Core Docs pass |

## Phase 1 — Foundation (shipped, 0.1.0)

- [x] Zero-dependency ES module runtime.
- [x] Two-buffer frame model: `color` pixels plus additive `light`.
- [x] Pure effects (`draw(p, t, o)`) and simulated effects (`create(o)`).
- [x] Seeded randomness and deterministic output.
- [x] Palette options with ramp resampling.
- [x] Effect authoring contract in `docs/AUTHORING.md`.
- [x] CLI tooling: `new`, `render`, `check`, `list`, `sheets`.
- [x] Sprite sheet export with frame rects, durations and pivot metadata.
- [x] MIT license and third-party notices.

## Phase 2 — Acting and delivery (shipped, 0.3.0)

- [x] `act` data on character effects: wind-up, contact freeze, recovery.
- [x] 12 whole moves chained from component effects.
- [x] 3D skeleton rig rendered to pixels, with pose-to-standing-body pixel mapping.
- [x] `createAct`, target reaction, shake and push.
- [x] `tools/act.mjs` strips, videos and acted sprite sheets.
- [x] Gallery with live playback, palette, seed, mirror, backdrop and character toggles.
- [x] GitHub Pages build and deploy workflow.
- [x] Claude Code skill and plugin packaging.

## Phase 3 — Documentation and hardening (current, Unreleased)

- [x] Add the Core Docs set: architecture, roadmap, changelog, knowledge, tasks, agents, design.
- [x] Link Core Docs from the README, including `DESIGN.md`.
- [ ] Keep every Core Doc at or below 200 lines.
- [ ] Audit docs against the real module and tool surface after each release.
- [ ] Document engine import recipes with the exact sprite sheet JSON fields.
- [ ] Add a short "which effect should I use" decision guide to the catalog.
- [ ] Record known limitations (ffmpeg optional, browser-only previews, no unit test runner).

## Phase 4 — Ecosystem (candidate work, not committed)

These are directions, not promises. Each needs a scoped issue before implementation.

- [ ] Engine-specific importers or snippets for Godot, Unity, GameMaker, Defold, LÖVE and Bevy.
- [ ] Optional TypeScript declaration file for the public core API.
- [ ] Performance budget per effect, measured by `tools/check.mjs`.
- [ ] More acted moves that reuse existing effects through `chain.js`.
- [ ] Gallery deep links per effect and shareable option presets.
- [ ] Accessibility pass on the gallery (keyboard flow, reduced motion, focus order).
- [ ] Automated visual regression snapshots for a reference subset of effects.

## Release policy

- Semantic versioning: `MAJOR.MINOR.PATCH`.
- A release updates `package.json` and `.claude-plugin/plugin.json` together.
- Before tagging: `node tools/check.mjs`, `node tools/index.mjs`, `node tools/build-gallery.mjs`.
- `CHANGELOG.md` gets a dated section for every release; `Unreleased` stays at the top.

## Non-goals

- Shipping image assets for the effects. Effects stay code-only.
- Adding runtime dependencies to `src/core`.
- Replacing the effect contract with a framework-specific API.
- Storing generated output (`records/`, `sheets/`, `dist/`) as source of truth.
