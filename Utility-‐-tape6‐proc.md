<!-- markdownlint-disable-next-line first-line-heading -->

The main utility of the package is `tape6-proc`. It runs test files in separate processes and supports TypeScript natively without transpilation.

# Usage

Assuming that the tests are properly configured (see [Set-up tests](https://github.com/uhop/tape-six/wiki/Set-up-tests)),
it can be invoked without arguments:

```bash
npx tape6-proc
```

`tape6-proc` is modelled after [tape6](https://github.com/uhop/tape-six/wiki/Utility-%E2%80%90-tape6)
and can be used the same way.

# Configuring `tape6-proc`

`tape6-proc` supports the same configuration as [tape6](https://github.com/uhop/tape-six/wiki/Utility-%E2%80%90-tape6).

Additionally it supports the following flags:

- `--runFileArgs ARGS` &mdash; sets the arguments to pass to the interpreter running test files.
  - Shortcut: `-r ARGS`.
  - This flag can be used multiple times.

This flag is used mostly with Deno to supply additional arguments to the test file. On Deno and Bun these arguments will follow the `run` command.

For example, we want to add `-A` (`--allow-all` permissions) to run a test file:

```bash
deno run -A `tape6-proc --self` --runFileArgs -A
```

We can use it multiple times to supply several arguments, e.g., fine grained permissions:

```bash
deno run -A `tape6-proc --self` -r --allow-read -r --allow-env
```

# Implementation details

Technically, `tape6-proc` is an executable command-line utility, which is set to be executed with
the current Node. If you want to use it in different environments, you can use the `--self` flag:

Example of `package.json`:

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

With scripts like above you can test your project in different environments:

```bash
npm test
npm run test:bun
npm run test:deno
```

## Test environment

All environments spawn child processes to run tests using [dollar-shell](https://www.npmjs.com/package/dollar-shell).
