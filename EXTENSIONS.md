# Extensions on `pixelfx`

This tool is based on **[patch-gg/pixelfx](https://github.com/patch-gg/pixelfx)**, licensed under the **MIT License** (`Copyright (c) 2026 Patch`, `Copyright (c) 2026 Hugo Duprez`, see [`LICENSE`](LICENSE)).

Upstream effects and core engine files remain untouched, with only minimal module-export adjustments so game projects can reuse core helpers and shaders/effects without duplicating engine code.

## Engine / Module Adjustments

- [`src/fx/nature/toxic-puddle.js`](src/fx/nature/toxic-puddle.js): exported `surf`, `pool`, and `bubbles` helpers so game-specific effect scripts can compose on top of them.

## Local Docs & Tooling
- Added Turkish usage guide (`TR-KULLANIM.md`), architecture/task docs (`AGENTS.md`, `ARCHITECTURE.md`, `DESIGN.md`, `ROADMAP.md`, `TASKS.md`, `CHANGELOG.md`), and Windows icon (`icon.ico`, `gallery/favicon.svg`).
