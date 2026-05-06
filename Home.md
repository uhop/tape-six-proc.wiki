# Dashboard

[![Node.js CI][node-ci-img]][node-ci-url]
[![NPM version][npm-img]][npm-url]

[npm-img]: https://img.shields.io/npm/v/tape-six-proc.svg
[npm-url]: https://npmjs.org/package/tape-six-proc
[node-ci-img]: https://github.com/uhop/tape-six-proc/actions/workflows/tests.yml/badge.svg
[node-ci-url]: https://github.com/uhop/tape-six-proc/actions/workflows/tests.yml

`tape-six-proc` is a helper for [tape-six](https://www.npmjs.com/package/tape-six)
to run tests in separate processes. It works with Node, Deno, and Bun,
and supports TypeScript natively without transpilation.

The standard `tape6` runner uses worker threads. `tape6-proc` spawns each test file
in its own subprocess instead, providing full process isolation.

See the [tape-six wiki](https://github.com/uhop/tape-six/wiki) for details on writing tests and configuration.

# How to use

1. Install `tape-six-proc` in your project: `npm i -D tape-six-proc`.
2. Write tests using [tape-six](https://www.npmjs.com/package/tape-six).
3. Configure your tests: [set-up tests](https://github.com/uhop/tape-six/wiki/Set-up-tests).
4. Run tests: `npm test`.

# Available utilities

Test files are directly executable with `node`, `deno`, or `bun`.
This package provides a utility to run them in isolated processes:

- [tape6-proc](./Utility-‐-tape6‐proc) &mdash; run tests in separate processes.

# AI agents

If you are an AI coding agent, see [AGENTS.md](https://github.com/uhop/tape-six-proc/blob/master/AGENTS.md) for project conventions, commands, and architecture.

LLM-friendly documentation:

- [llms.txt](https://github.com/uhop/tape-six-proc/blob/master/llms.txt) &mdash; concise reference.
- [llms-full.txt](https://github.com/uhop/tape-six-proc/blob/master/llms-full.txt) &mdash; full reference with architecture details.

# Formalities

The project is distributed under the 3-clause BSD license.

Other pages:

- [Release notes](./Release-notes).
