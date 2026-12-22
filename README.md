# slashCopyright

A Claude Code skill. Type `/copyright [REPO]` and it makes a project's copyright and licence complete:

- checks the project is yours (not a fork, other authors named);
- asks before it lets a Sonnet or Haiku agent read the project and suggest a licence (dependency licences, host rules, your earlier choices), then asks you to pick;
- writes LICENSE (text from GitHub's licence API), the licence field in Cargo.toml / package.json / pyproject.toml, and the README's License section;
- puts `Copyright © YEAR LudaLunizz` + `SPDX-License-Identifier` at the top of the source files, and leaves other people's notices and generated files alone.

It edits the working tree and stops. Committing and pushing happen only when you say so.

## Files

- `skill/copyright/SKILL.md`: the steps.
- `skill/copyright/stamp.py`: adds the header to the git-tracked source files (dry run unless `--write`). Check: `python3 skill/copyright/stamp.py --selftest`.

## Install

Link `skill/copyright` into a skills folder, for example a noname environment: `ln -s "$PWD/skill/copyright" ~/.config/noname/envs/test/.claude/skills/copyright`.

## License

Copyright © 2026 LudaLunizz.

slashCopyright is licensed under the GNU General Public License v3.0 only (GPL-3.0-only, see [LICENSE](LICENSE)). It comes with no warranty.
