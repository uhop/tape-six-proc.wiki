<!-- markdownlint-disable-next-line first-line-heading -->

> **Deprecated:** `tape6-proc` ships with [tape-six](https://www.npmjs.com/package/tape-six) since 1.18.0. The current page is [tape6-proc](https://github.com/uhop/tape-six/wiki/Utility-%E2%80%90-tape6-proc) in the tape-six wiki. To move, remove `tape-six-proc` from your dependencies and update `tape-six` to `^1.18.0` in the same change; your scripts stay the same.

The main utility of the package is `tape6-proc`. It runs test files in separate processes and supports TypeScript natively without transpilation.

# Usage

With tests properly configured (see [Set-up tests](https://github.com/uhop/tape-six/wiki/Set-up-tests)),
it can be invoked without arguments:

```bash
tape6-proc
```

`tape6-proc` follows the same conventions as [tape6](https://github.com/uhop/tape-six/wiki/Utility-%E2%80%90-tape6)
and accepts the same arguments.

# Configuring `tape6-proc`

`tape6-proc` supports the same configuration as [tape6](https://github.com/uhop/tape-six/wiki/Utility-%E2%80%90-tape6).

Additionally, it supports the following options:

- `--runFileArgs ARGS` &mdash; sets the arguments to pass to the interpreter running test files.
  - Shortcut: `-r ARGS`.
  - This flag can be used multiple times.
- `--info` &mdash; prints runtime, reporter, parallelism, flags, and test files, then exits.
- `--help` (`-h`) &mdash; show help message and exit.
- `--version` (`-v`) &mdash; show version and exit.

Options that take a value accept both `--flags FO` (space-separated) and `--flags=FO` (`=`-separated) forms.

> **Note:** the `=` form does not support shell-style quoting of the value (e.g. `--flags="FO"` won't work as expected). Use the space-separated form when values need quoting: `--flags "FO"`.

The `--runFileArgs` option is mainly used with Deno to pass permissions to spawned test files.

For example, to add `-A` (`--allow-all` permissions):

```bash
deno run -A `tape6-proc --self` --runFileArgs -A
```

Use it multiple times for fine-grained permissions:

```bash
deno run -A `tape6-proc --self` -r --allow-read -r --allow-env
```

# Stopping tests early

`tape6-proc` talks to each test process over a control channel (the child's
stdin), so it can stop a worker mid-run — not just stop launching new files.

- **Fail once.** With the `O` flag (`--flags O`), the first failure stops the
  run _and_ drains the test files still in flight. Each running test is
  cancelled at its next assertion, its `t.signal` fires, and its cleanup hooks
  (`finally` / `afterEach` / `afterAll`) run before the process exits.

  ```bash
  tape6-proc --flags FO
  ```

- **Per-worker time limit.** Set `TAPE6_WORKER_TIMEOUT` (milliseconds) to give
  each worker a wall-clock budget. On expiry the worker is terminated the same
  way a failure drains it. If it exits before its tests finish, the file fails
  with `process has failed, timed out`. Disabled by default (`0`).

  ```bash
  TAPE6_WORKER_TIMEOUT=30000 tape6-proc --flags FO
  ```

- **Grace period before force-kill.** After asking a worker to stop, the runner
  waits `TAPE6_GRACE_TIMEOUT` milliseconds (default `5000`) for it to drain and
  exit, then force-kills it. Raise it if your cleanup hooks need longer (tearing
  down servers, containers, temp dirs); a test that ignores its signal entirely
  is force-killed once the grace period elapses.

  ```bash
  TAPE6_GRACE_TIMEOUT=15000 tape6-proc --flags FO
  ```

These behaviors require a `tape-six` version that ships the worker control
channel; `tape6-proc` drives it but the cooperative drain runs inside the
`tape-six` runtime.

# Implementation details

By default, `tape6-proc` runs under Node. To use it with Bun or Deno, use the `--self` flag
to get the script path:

```jsonc
{
  "scripts": {
    "test": "tape6-proc --flags FO",
    "test:node": "tape6-proc --flags FO",
    "test:bun": "bun run `tape6-proc --self` --flags FO",
    "test:deno": "deno run -A `tape6-proc --self` --flags FO -r -A"
  }
}
```

Then test in different environments:

```bash
npm test
npm run test:bun
npm run test:deno
```

## Test environment

All runtimes spawn child processes through `node:child_process`, which Node, Bun, and Deno implement alike.
