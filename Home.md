<!-- markdownlint-disable-next-line first-line-heading -->

`tape-six-proc` is a helper for [tape-six](https://www.npmjs.com/package/tape-six)
to run tests in separate processes.

Please consult the [tape-six wiki](https://github.com/uhop/tape-six/wiki) for more information.

# How to use

1. Install `tape-six-proc` in your project: `npm i -D tape-six-proc`.
2. Write tests.
3. Configure your tests: [set-up tests](https://github.com/uhop/tape-six/wiki/Set-up-tests).
4. Run tests: `npm test`.

# Available utilities

Test files are directly executable with `node` or `deno` or `bun` or in a browser.
[tape-six](https://www.npmjs.com/package/tape-six) helps to organize tests. This package
provides a utility to run tests in isolated processes:

- [tape6-proc](./Utility-‐-tape6‐proc) to run tests in separate processes.

# Formalities

The project is distributed under the 3-clause BSD license.

Other pertinent information:

- [Release notes](./Release-notes).
- [Working on this project](./Working-on-this-project).
