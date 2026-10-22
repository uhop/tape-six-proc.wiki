# tape-six-proc

[![Node.js CI][node-ci-img]][node-ci-url]
[![NPM version][npm-img]][npm-url]

[npm-img]: https://img.shields.io/npm/v/tape-six-proc.svg
[npm-url]: https://npmjs.org/package/tape-six-proc
[node-ci-img]: https://github.com/uhop/tape-six-proc/actions/workflows/tests.yml/badge.svg
[node-ci-url]: https://github.com/uhop/tape-six-proc/actions/workflows/tests.yml

> **Deprecated:** `tape6-proc` ships with [tape-six](https://www.npmjs.com/package/tape-six) since 1.18.0, so this package is no longer needed. To move, remove `tape-six-proc` from your dependencies and update `tape-six` to `^1.18.0` in the same change. The `tape6-proc` command, its options, and your scripts stay the same, and 1.18.0 carries the exit-status fixes made here after 1.3.1. The documentation is now [tape6-proc](https://github.com/uhop/tape-six/wiki/Utility-%E2%80%90-tape6-proc) in the tape-six wiki.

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

# Search

&#128269; **[Search this wiki](https://uhop.github.io/wiki-search/app/?wiki=uhop/tape-six-proc)** &mdash; ranked, deep-linked search via [wiki-search](https://github.com/uhop/wiki-search); [install the bookmarklet](https://uhop.github.io/wiki-search/) to search in place. Fallback: [GitHub wiki search](https://github.com/search?q=repo%3Auhop%2Ftape-six-proc&type=wikis).

# Documentation

Test files are directly executable with `node`, `deno`, or `bun`.
This package provides a utility to run them in isolated processes:

- [tape6-proc](Utility-‐-tape6‐proc) &mdash; run tests in separate processes.
- [Release notes](Release-notes) &mdash; what changed in each version.

# AI agents

If you are an AI coding agent, see [AGENTS.md](https://github.com/uhop/tape-six-proc/blob/main/AGENTS.md) for project conventions, commands, and architecture.

LLM-friendly documentation:

- [llms.txt](https://github.com/uhop/tape-six-proc/blob/main/llms.txt) &mdash; concise reference.
- [llms-full.txt](https://github.com/uhop/tape-six-proc/blob/main/llms-full.txt) &mdash; full reference with architecture details.

# Formalities

The project is distributed under the 3-clause BSD license.
