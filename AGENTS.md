# Agents

Governance for AI coding agents and humans working in this repository. The global agent rules still apply; this
file adds project-specific ones.

## Read order

1. `README.md` — what the project is and how it is used.
2. `ARCHITECTURE.md` — runtime layers and the effect contract.
3. `KNOWLEDGE.md` — invariants and gotchas. Skipping this causes most regressions.
4. `docs/AUTHORING.md` — the contract for writing an effect.
5. `TASKS.md` — current intent; `CHANGELOG.md` — what shipped.

## Roles

| Role | Responsibility |
|---|---|
| **Implementer** | Makes the smallest correct change in the responsible file. Runs one verification pass. |
| **Reviewer** | Checks invariants, generated files, determinism, layering and the 200-line doc limit. Does not rewrite the change. |
| **Release** | Syncs `package.json` and `.claude-plugin/plugin.json`, updates `CHANGELOG.md`, runs the CI commands, tags. |

One agent may hold more than one role, but review must be a separate pass from implementation. Do not open a
subagent chain for a single-file task unless the user asks for it.

## Coding guidelines

- **Read before edit.** Read the current file contents first. For files over ~350 lines, get an outline and read
  the target range. Never edit from memory.
- **Surgical edits.** Replace only the changed block. Do not rewrite a file to change one function.
- **Respect layering.** Effects import from `src/core/index.js`; core never imports from `src/fx`. Tools may
  import both. The gallery consumes the public API.
- **No runtime dependencies.** `src/core` and `src/fx` use only standard JavaScript. `esbuild` is build-time only.
- **No nondeterminism.** Effects must not call `Math.random()` or `Date`. Use `Rng` from `o.seed`.
- **No image assets.** Effects draw pixels; do not add PNGs, atlases or textures to the library.
- **Generated files are read-only.** `src/fx/index.js`, `docs/CATALOG.md` and the README count/catalog markers are
  produced by `node tools/index.mjs`. Change the source and regenerate.
- **Keep docs short.** Every Core Doc stays at or below 200 lines. Split rather than grow.
- **No empty promises.** Report what was run and what it returned. Do not claim a check passed without output.
- **Safe git only.** Never use `git reset --hard`, `git push --force`, `git clean -fd` or `git checkout .`.

## Verification commands

Run from the repository root. Node 18+ is required; ffmpeg is optional.

| Command | When | What it proves |
|---|---|---|
| `node tools/check.mjs` | Any effect change | Meta, spills, seams, unseeded randomness, slow frames |
| `node tools/check.mjs <id>` | One effect | The same checks, scoped |
| `node tools/render.mjs <id>` | Any visual change | Writes `records/<category>/<name>/contact.png` |
| `node tools/render.mjs <id> --gif` | Motion change | Animated preview (needs ffmpeg) |
| `node tools/act.mjs <id>` | Act or timing change | 12 fps act strip at `records/act/` |
| `node tools/act.mjs <id> --sheet` | Acted export change | Acted sprite sheet |
| `node tools/index.mjs` | New/removed effect or category | Regenerates registry, catalog and README markers |
| `node tools/build-gallery.mjs` | Gallery change | Bundles `dist/gallery` and `dist/page` |
| `node tools/serve.mjs` | Manual gallery check | Serves the live gallery on localhost |
| `npm run check` / `npm run render` / `npm run gallery` | Convenience | Same as the matching CLI above |

There is no unit test runner. `tools/check.mjs` is the automated gate; visual inspection of the rendered output
is mandatory for visual work.

## Effect change checklist

- [ ] File is `src/fx/<category>/<name>.js`, kebab-case, and imports only from core.
- [ ] `meta` has `name`, `desc`, `tags`, `size`, `origin`, `duration`, `loop`, `fps`, `bg`, `options`.
- [ ] Pure effects are a function of `t` alone; simulated effects use `update(dt)` correctly.
- [ ] All randomness comes from `o.seed`.
- [ ] One-shot draws nothing at `t = duration`; loop has no seam.
- [ ] `o.palette` is honored through `fit()`.
- [ ] Character effects export `act` and, where needed, `actorAlpha`.
- [ ] Adapted recipes carry the required two-line credit.
- [ ] `node tools/check.mjs <id>` passes.
- [ ] The contact sheet and, for motion, the act strip were actually looked at.

## Review checklist

- [ ] The change is in the right layer and the smallest responsible file.
- [ ] No generated file was hand-edited.
- [ ] No new dependency, asset or nondeterministic call.
- [ ] Public API and sprite sheet metadata remain backward compatible.
- [ ] `CHANGELOG.md` describes user-visible changes.
- [ ] Docs affected by the change were updated and remain under 200 lines.
- [ ] Verification output is included in the report.

## Release checklist

1. `node tools/check.mjs` passes for the whole library.
2. `node tools/index.mjs` leaves no unexpected diff.
3. `node tools/build-gallery.mjs` succeeds.
4. `package.json` and `.claude-plugin/plugin.json` share the same version.
5. `CHANGELOG.md` has a dated section and an empty `Unreleased` section above it.
6. Tag and push through the normal additive git workflow; never force-push.

## Escalation

Stop and ask the user when:

- A change would break the effect contract or sprite sheet metadata.
- A check fails for reasons unrelated to the change.
- The fix requires a new dependency or an image asset.
- Two Core Docs would need to merge or exceed the line limit.
- Git history or uncommitted work would be altered.
