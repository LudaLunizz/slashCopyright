# Contributing

Issues and pull requests are welcome. This file is the setup and the exact
commands; the [README](README.md) says what slashCopyright does.

## Setup

| Path | What it is |
|---|---|
| `skill/copyright/SKILL.md` | The steps Claude follows for `/copyright`. |
| `skill/copyright/stamp.py` | Adds the copyright + SPDX header to source files. Python 3 standard library and `git` only. |

Nothing to build. Link `skill/copyright` into a Claude Code skills folder to try it.

## Before you open a pull request

These are what CI runs (`.github/workflows/`):

```sh
python3 skill/copyright/stamp.py --selftest
```

## Conventions

- **GitHub Actions are pinned to a full commit SHA** with the version in a
  comment; Dependabot proposes updates.

## Issues and pull requests

What you contribute is licensed like the rest of the project: GPL-3.0-only OR MIT.

Open an issue first for anything beyond a typo, saying what you want and why.
Work on a branch named `<issue number>-short-name`, and start the pull request
description with `Closes #<number>`. Wait for CI to be green; the maintainer
merges with a rebase (linear history).
