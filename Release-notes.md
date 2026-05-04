# Release notes

## 1.2.9 — 2026-05-03

Tooling-and-CI bundle. No public API changes; the runtime behaviour of `tape6-proc` is unchanged from 1.2.8.

- **`js-check` tooling.** Added `tsconfig.check.json` + `js-check` npm script per the cross-project [dual-tsconfig js-check pattern](https://github.com/uhop/dynamodb-toolkit) — runs TypeScript-as-linter (`checkJs` + `noUnusedLocals` + `noUnusedParameters`) over `bin/` and `src/` `.js` sources without ESLint's transitive-dep weight. Initial run surfaced 11 errors, all from one structural shape (the parent class `EventServer` in `tape-six` has no `.d.ts` so TS sees an empty base — every `this.X` / `self.X` referencing an inherited field/method failed with `TS2339`). Resolved with two narrow `/** @type {*} */` casts (one in `src/TestWorker.js#makeTask`, one on `worker` construction in `bin/tape6-proc-node.js`); no real findings, but the check is in place to catch future code-shape regressions. New devDeps: `typescript`, `@types/node`. Wired into CI as a step in the Node job.
- **Cross-runtime CI matrices.** Reworked `.github/workflows/tests.yml` from a single Node-only matrix into three parallel jobs (`test-node` × {ubuntu, windows, macOS} × {20, 22, 24, 25}, `test-bun` × OS, `test-deno` × OS), each with `fail-fast: false` so a single-cell failure doesn't mask the rest. Bun job uses `oven-sh/setup-bun@v2`; Deno job uses `denoland/setup-deno@v2` with `deno-version: v2.x`. Top-level `permissions: contents: read` for hardening.
- **BYO assertion library.** Following the `tape-six` 1.9.0 BYO catalog convention, `chai` was removed from devDeps. The `AssertionError` rendering CI smoke-test is fully covered by `tests/test-assert.js` (using `node:assert`); `tests/manual/test-chai.js` is retained as a hand-runnable visual demo for users who want to see chai integration — they `npm install chai` ad-hoc when exercising it. Tests/asserts on Node + Bun + Deno: 4 / 5 (down from 7 / 11; the drop is the two chai tests × 6 asserts).
- **Tuned dependabot.** `.github/dependabot.yml` now uses `versioning-strategy: 'increase-if-necessary'` (PRs only fire when a new version escapes the declared caret range — i.e., only major bumps generate version-update PRs) and groups all matching updates per ecosystem into one PR per cycle. Security advisories remain a separate, always-on channel labeled `security`. Net effect: 0–2 PRs per week per ecosystem instead of one PR per direct dep per week.
- **Dependency refresh.** `tape-six` `^1.7.13` → `^1.9.0` (pulls in `t.plan(n)` informational diagnostic + `registerTesterMethod` plugin registrar + `Tester` declared as TS interface for module augmentation + the BYO library catalog wiki pages); `dollar-shell` `^1.1.13` → `^1.1.14` (Bun `FileSink` adapter abort-path fix). Both well within previously-declared caret ranges; the bumps were intentional rather than dependabot-triggered.

## Earlier releases

The current 1.x series:

- 1.2.8 _Fixed Bun stdout flush bug. Added GitHub Actions CI. Updated dependencies._
- 1.2.7 _Added `--help` and `--version` flags. Updated dependencies._
- 1.2.6 _Updated dependencies. Added AI agent rule files. Improved workflows._
- 1.2.5 _Synchronized with `tape-six` 1.7.6+. Simplified CLI via shared config utilities. Added `--info` flag. Fixed Deno stdout flush._
- 1.2.4 _Synchronized with `tape-six` 1.7.4. Added Min reporter support. Improved docs and npm keywords._
- 1.2.3 _Updated dependencies, cleaned up docs, added AI-friendly links and TS info._
- 1.2.2 _Synchronized the implementation with `tape-six` 1.7.0._
- 1.2.1 _Synchronized the implementation with `tape-six` 1.5.1._
- 1.2.0 _Updated dependencies and synchronized the implementation with `tape-six` 1.5.0._
- 1.1.6 _Updated dependencies._
- 1.1.5 _Updated dependencies._
- 1.1.4 _Updated dependencies._
- 1.1.3 _Updated dependencies._
- 1.1.2 _Fixed bug with Deno (spawned process can end before processing streams (stdout/stderr))._
- 1.1.1 _Updated dependencies._
- 1.1.0 _Added support for stdout/stderr and `tape-six` 1.3.4._
- 1.0.2 _Fixed concurrency detection. Updated dependencies._
- 1.0.1 _Updated dependencies._
- 1.0.0 _The first official release._

Previous releases:

- 0.12.1 _Updated dependencies, which included fixes for Deno._
- 0.12.0 _Initial release._
