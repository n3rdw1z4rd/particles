# SMOKE_UI.md: moving this repo from smoke-ui to `@n3rdw1z4rd/core`

`@n3rdw1z4rd/smoke-ui`, `@n3rdw1z4rd/smoke-ui-components` and `@n3rdw1z4rd/smoke-ui-node-graph` have
moved into `@n3rdw1z4rd/core`, and the old packages are being deprecated. This file says what this
repo needs to change. It was written from a read of the code; nothing here has been changed yet.
Delete this file in the PR that finishes the work.

Written 2026-12-13, against `main` at `21d8c14`.

## Before you start

- **Core needs a release with smoke-ui in it.** The merge is on core's branch
  [`claude/merge-smoke-ui`](https://github.com/n3rdw1z4rd/core/tree/claude/merge-smoke-ui), not yet
  released. Use the first core version after 0.26.2 that includes it; the owner publishes core and
  picks the version, so don't bump or publish anything yourself. To try it before then, build core
  from that branch (`npm ci && npm run build`) and `npm link` it, or install `file:` a packed copy
  (`npm pack`): core has no `prepare` script, so installing straight from GitHub gets no `dist/`.
- **Reference:** core's docs site, https://n3rdw1z4rd.github.io/core/ (in core's repo: `docs/`,
  run with `npm run docs`): the smoke-ui pages (`docs/smoke-ui/`), the graph editor
  (`docs/graph/editor.md`) and the API reference. Also `src/smoke-ui/components/CONSOLIDATION.md`
  (the plan for shared components, and which app copies they replace).
- **Don't change versions** in this repo's `package.json`; the owner handles versioning.

## 1. Switch packages

**Dependencies**
- `package.json`: remove `@n3rdw1z4rd/smoke-ui` (^0.2.0) and `@n3rdw1z4rd/smoke-ui-components` (^0.1.1); raise `@n3rdw1z4rd/core` (^0.20.0) to the release with smoke-ui. That is a big jump for core and for the components (0.1.1 → everything up to the merge, with docks, sheets and number fields): read core's changes since 0.20 first.

**JSX:** in `tsconfig.json`, set `"jsxImportSource": "@n3rdw1z4rd/core"` (keep `"jsx": "react-jsx"`).

**Vite:** in `vite.config.ts`, import the plugin as
`import { smoke } from '@n3rdw1z4rd/core/smoke-ui/vite-plugin';` (still `plugins: [smoke()]`).

**Imports** (10 files; 24 `computed(` calls become `Signal.computed(`):

| File | Now | Becomes |
|---|---|---|
| `src/app/controls.ts` | `{ computed, Signal }` from `@n3rdw1z4rd/smoke-ui` | `Signal` from `@n3rdw1z4rd/core` (`computed(fn)` → `Signal.computed(fn)`) |
| `src/app/store.ts` | `{ computed, Signal }` from `@n3rdw1z4rd/smoke-ui` | `Signal` from `@n3rdw1z4rd/core` (`computed(fn)` → `Signal.computed(fn)`) |
| `src/app/ui-state.ts` | `{ Signal }` from `@n3rdw1z4rd/smoke-ui` | `Signal` from `@n3rdw1z4rd/core` |
| `src/main.tsx` | `{ computed }` from `@n3rdw1z4rd/smoke-ui` | `Signal` from `@n3rdw1z4rd/core` (`computed(fn)` → `Signal.computed(fn)`) |
| `src/main.tsx` | `{ setTheme }` from `@n3rdw1z4rd/smoke-ui-components` | the same names from `@n3rdw1z4rd/core/smoke-ui/components` |
| `src/ui/action-bar.tsx` | `{ computed }` from `@n3rdw1z4rd/smoke-ui` | `Signal` from `@n3rdw1z4rd/core` (`computed(fn)` → `Signal.computed(fn)`) |
| `src/ui/controls-dom.tsx` | `{ computed, Signal }` from `@n3rdw1z4rd/smoke-ui` | `Signal` from `@n3rdw1z4rd/core` (`computed(fn)` → `Signal.computed(fn)`) |
| `src/ui/controls-dom.tsx` | `{ Checkbox, Slider }` from `@n3rdw1z4rd/smoke-ui-components` | the same names from `@n3rdw1z4rd/core/smoke-ui/components` |
| `src/ui/dock.tsx` | `{ computed }` from `@n3rdw1z4rd/smoke-ui` | `Signal` from `@n3rdw1z4rd/core` (`computed(fn)` → `Signal.computed(fn)`) |
| `src/ui/matrix-editor.ts` | `{ Signal }` from `@n3rdw1z4rd/smoke-ui` | `Signal` from `@n3rdw1z4rd/core` |
| `src/ui/script-editor.tsx` | `{ computed }` from `@n3rdw1z4rd/smoke-ui` | `Signal` from `@n3rdw1z4rd/core` (`computed(fn)` → `Signal.computed(fn)`) |
| `vite.config.ts` | `smoke` from `@n3rdw1z4rd/smoke-ui/vite-plugin` | `smoke` from `@n3rdw1z4rd/core/smoke-ui/vite-plugin` |

smoke-ui 0.2 → core: nothing in smoke-ui's API changed between 0.2.0 and 0.4.1 beyond additions, so the import changes above are all it takes.

**Docs:** `README.md` (lines 24, 131, 155, 171) names smoke-ui and smoke-ui-components; point them at core.

## 2. Behaviour to check

- **There is one `Signal` now.** smoke-ui's `Signal` and core's were two classes; core's `Signal` now does the dependency tracking that `Signal.computed` and JSX bindings use, so a core `Signal` can be bound in JSX and read inside a computed. Code that kept the two apart (or converted one into the other) can stop.
- **A computed value is read-only.** `Signal.computed` returns a `ComputedSignal`, whose `set()` throws (it used to accept the value until the next recalculation overwrote it). Checked for this repo: nothing calls `set()` on a computed value.
- **The default theme** is now applied when the first component renders, not on import (core's modules are marked side-effect free, so a bundler drops import-time code). It only fills in `--smoke-*` values the page hasn't set, so a `setTheme()` call before the first render is kept. If any stylesheet here reads `--smoke-*` variables *before* a component has rendered, call `ensureTheme()` (from `@n3rdw1z4rd/core/smoke-ui/components`) at startup.
- **`Slider`'s readout** was a fixed 36px span; the range now stretches to fill its row and the readout is at least 3.5em and muted. Props are unchanged (`format` is new and optional). Look at every panel with sliders.
- `unmount(node)` still runs cleanups and detaches the whole subtree, as before.

## 3. Replace this repo's own copies with shared components

This repo has an older copy of the `src/ui/` folder that apparatus has.

- **Available in core now**:
  - `src/ui/confirm-reset.tsx` (`ConfirmReset`) → `confirmBox(title, text, ok?, cancel?, danger?)`,
    which resolves to `true` or `false`.
  - `SeedInput` in `src/ui/controls-dom.tsx:11` → `SeedField({ signal })` (it takes a Signal instead
    of reading the store, and adds a random-seed button).
  - `Stats` in `src/main.tsx:24` → `StatusBar({ inline: true })` with one child per value (it keeps
    the one-line `·`-separated look), or one `Stat` per value.
  - `Btn` / `ActionBar` (`src/ui/action-bar.tsx`) → `ActionBar` / `ActionButton` (`hidden` and
    `state` become Signals, e.g. `Signal.computed(...)`), and `Icon` (`src/ui/icons.tsx`) → `Icon`,
    with this app's own shapes added by `registerIcons`.
  - `SheetGrip` (`src/ui/dock.tsx:14`) → `SheetGrip({ fraction: sheetFraction })`, or the whole
    sheet as `BottomSheet`.

## 4. Check

- `npm run build` (type-check included) passes, with no `@n3rdw1z4rd/smoke-ui` left:
  `grep -rn "smoke-ui" src` should only find `@n3rdw1z4rd/core/smoke-ui...` imports.
- Run it: the control panel (sliders, checkboxes, the seed field), the action bar, the reset dialog, and the phone layout with its sheet grip.
