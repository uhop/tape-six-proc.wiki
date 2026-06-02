# Release notes

## 1.3.1 — 2026-06-01

Dependency-refresh patch. No `tape-six-proc` API or behaviour changes; the payload is raising the `tape-six` floor to a version that cures a Bun subprocess hang in proc-mode test runs.

- **Bun proc-mode hang fixed (via `tape-six` 1.10.1).** Under Bun, a spawned worker that emitted its JSONL event stream through `console.log` hit a native-fd write path that bypasses `process.stdout` — silently dropping output and, under concurrency (≥16 workers), stalling the parent's stdout read entirely, so the runner never read the worker's top-level `end` and hung indefinitely. This was the hard hang the 1.3.0 control channel exposed (it converted the older silent false-pass into a deterministic hang). The cure lives in `tape-six` 1.10.1, whose reporters now write through `process.stdout.write` on Bun — `tape-six-proc` itself needs no code change. Node and Deno were never affected. Verified against `stream-json`'s full `test:proc:bun` suite (668 tests / 1,365 asserts): a deterministic 6/6 hang on `tape-six` 1.10.0 became a clean pass on 1.10.1.
- **Dependency refresh.** `tape-six` `^1.10.0` → `^1.10.1` (the Bun reporter fix above; the floor is now the version that contains it); `dollar-shell` `^1.1.14` → `^1.2.1` (adds the `DSH_FORCE_NODE` escape hatch and the `dollar-shell/node` raw-Node-streams entry — neither changes behaviour on the default `Bun.spawn` write path `tape-six-proc` uses).
- **Verification.** Full suite green on Node / Bun / Deno (4 tests / 5 asserts); `js-check` (`tsc`) and `prettier` clean. Downstream `stream-json` proc-mode suite confirmed the Bun fix end-to-end.

## 1.3.0 — 2026-05-30

Worker control channel — early test termination. A stdin control plane (runner → worker) that lets the runner stop a child process mid-run, complementing the existing stdout/stderr data plane (worker → reporter).

- **Worker control channel.** Each test file is now spawned with `stdin: 'pipe'`. To stop a worker the parent writes a line-delimited `terminate` command and EOFs stdin; the child — the `tape-six` runtime, which opens the channel when `TAPE6_CONTROL` is set — drains a running test through `reporter.terminate()` (`t.signal` fires and cleanup hooks run) and then exits. This makes **`failOnce` (flag `O`) actually stop in-flight workers**, not just stop scheduling new files, and enables a **per-worker wall-clock deadline** via `TAPE6_WORKER_TIMEOUT` (default 0 = off). A child that won't drain within `TAPE6_GRACE_TIMEOUT` (default 5000 ms) is force-killed (`SIGTERM`); a premature exit with no top-level `end` is still surfaced as an error.
- **Bun summary-flush race fixed for real.** Completion is now keyed off _reading_ the child's top-level `end` rather than racing the child's own exit — the child stays alive after `end` until the parent drives its exit through the control channel. Because the parent consumes `end` before tearing down the stdout pipe, the dropped-tail window that intermittently suppressed the Bun summary banner is gone (verified 8/8 runs). Supersedes the 1.2.8 workaround.
- **Requires `tape-six` 1.10.0+.** The child-side listener lives in `tape-six` itself (`src/utils/control-channel.js`) because `tape-six-proc` spawns the test file directly with no wrapper — so there is no `tape-six-proc` code in the child, and the dependency floor moves `^1.9.0` → `^1.10.0`. The parent-side write path is runtime-agnostic: `dollar-shell` (`^1.1.14`) already exposes `worker.stdin` as a Web `WritableStream` uniformly across Node, Bun, and Deno.
- **Verification.** Full suite green on Node / Bun / Deno (4 tests / 5 asserts); `js-check` (`tsc`) and `prettier` clean. Manual integration fixtures under `tests/manual/cc/` (not in the default test glob) exercise failOnce-drain, the worker-deadline kill, and crash paths.
- **Dependency refresh.** `tape-six` `^1.9.0` → `^1.10.0`; `@types/node` `^25.6.0` → `^25.9.1`.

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
