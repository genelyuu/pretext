# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

@AGENTS.md

AGENTS.md (imported above, and also the target of `.cursor/rules/agents.mdc`) is the project's rulebook: intent, how to
fix a mismatch, implementation notes, validation and demo rules. What follows only adds the commands and the map.

## Commands

Bun is the toolchain (`bun install` in a fresh checkout or worktree).

- `bun test --parallel`: unit tests, the harness's offline tests and the doc citation check, no browser.
  One file: `bun test src/layout.test.ts`; one test by name: `bun test src/layout.test.ts -t "<name>"`.
  `bunfig.toml` preloads `harness/watchdog.ts` for every test run.
- `bun run check`: `tsc` over the repo, then over `src/` alone under `tsconfig.build.json` (a missing `.js` import
  extension or a Node/Bun global is an error there), `oxlint --type-aware --deny-warnings`, `knip`, and a check that
  `src/generated/` matches its generators.
- `bun start`: demo server on port 3000, all interfaces (kills whatever holds the port first); demos at
  `/demos`. Windows: `bun run start:windows`.
- `bun run build:package` (emits `dist/`), `bun run package-smoke-test` (the only check that packs and imports the
  built package), `bun run site:build` (demo site; every push to `main` publishes it via `.github/workflows/pages.yml`).
- Browser harness, `bun harness <command>` (full flag list in the header of `harness/cli.ts`, `--help` prints it):
  `repin <chrome|firefox|safari> [--write]`, `record [--only-new]`, `check [--accept=<why>]`, `gate`, `equal <ref>`
  (`--offline` for a stand-in Canvas), `bench main`, `explain <id>` or `explain --text=… --width=… --font=…`.
  Default browsers are chrome, firefox and webkit-host side by side; it needs pinned browser copies and webkit-host
  built first (`harness/README.md`, Setup).
- Engine tables: `bun run generate:engine-break-data`, `bun run generate:webkit-generic-families` (by hand only,
  never in a build step; `DEVELOPMENT.md`, Engine Data).

## Architecture

Two public entry points: `src/layout.ts` (`@chenglou/pretext`: `prepare`/`layout` and the line APIs) and
`src/rich-inline.ts` (`@chenglou/pretext/rich-inline`: one paragraph broken across mixed-font items and boxes).

The split that shapes everything: `prepare()` does the one-time, expensive work and returns an opaque handle;
`layout()` and the line walkers are pure arithmetic over the handle's cached widths, run on every resize.

1. Analysis, `src/analysis.ts`: white-space handling, segmentation, and break opportunities from ports of each
   engine's own scan (`src/line-breaks.ts` for Blink/WebKit-style rules, `src/gecko-line-breaks.ts` for Firefox),
   driven by Unicode and engine tables in `src/generated/`. `src/graphemes.ts` and `src/han-kerning.ts` support it.
2. Measurement, `src/prepare.ts` over `src/measurement.ts`: Canvas `measureText` widths cached per font and segment,
   plus corrections at line edges. `getEngineProfile()` in `src/measurement.ts` holds every per-engine difference;
   behaviour differences go there and in its tables, not in branches elsewhere.
3. Line walking, `src/line-break.ts`, shared by `layout.ts` and `rich-inline.ts`; `src/line-text.ts` builds line text
   only for the APIs that return it.

Correctness is judged against real browsers, not unit tests: `harness/` records what pinned Chrome, Firefox and
WebKit lay out for the cases in `harness/cases/` (recordings in `harness/recordings/`, known losses in
`harness/accepted/`, `harness/counted/`, `harness/varying/`) and scores Pretext's prediction against them.
`harness/bench/` times a build against another. `pages/demos/` are the demos, which double as API usage examples.

Where to read more: `RESEARCH.md` (terms, intent, evidence, and the Decisions Log, to read before reversing a
decision), `harness/README.md` (how cases pass and grow), `PLATFORM_BUGS.md` (before touching an engine-profile
workaround or a line-fit tolerance), `ENGINE_FOLLOWUPS.md`, `TODO.md`, `DEVELOPMENT.md`.
