<!-- markdownlint-disable-next-line first-line-heading -->

This project uses git submodules, so the correct way to get it is:

```bash
git clone --recursive git@github.com:uhop/tape-six-proc.git
cd tape-six-proc
```

For older versions of `git`:

```bash
git clone git@github.com:uhop/tape-six-proc.git
cd tape-six-proc
git submodule update --init --recursive
```

Don't forget to install dependencies and run a build:

```bash
npm install
npm run build
```
