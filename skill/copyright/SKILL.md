---
name: copyright
description: Put the user's copyright and a licence on a project: pick the licence (a Sonnet or Haiku agent suggests one that fits the app, only after the owner says yes), then write LICENSE, the manifest licence fields, the README "License" section and a "Copyright © YEAR LudaLunizz" + SPDX header in the source files. Use when the user types /copyright or says "add copyright to X", "license this project", "which licence should X have", "put our copyright on everything".
argument-hint: "[REPO_PATH]"
---

# /copyright [REPO_PATH]

Make a project's copyright and licence complete and consistent. REPO_PATH defaults to the current git repo.
This is local work only: edit the working tree, show the result, stop. Commit, push and PRs follow the user's normal git workflow, and only when they say so.

- Holder: `LudaLunizz` (never a real name).
- Contact: `hello@ludalunizz.com`, the owner's public address. It is the only email that goes into a project; never the private ones (telenet, protonmail).
- Year: this year (`date +%Y`). Never change the year or text of a copyright line that is already there.
- Header script: `stamp.py` next to this file. Check it with `python3 stamp.py --selftest`.

## 1. Whose project is it

Never put the user's copyright on someone else's work.

- `git -C REPO remote -v`, and for a GitHub remote `gh repo view OWNER/NAME --json owner,isFork,parent,licenseInfo,visibility`.
  Not owned by LudaLunizz, or a fork: stop and ask. On a fork, at most the user's own new files get the header (pass them, not the repo, after asking).
- Other people in the history: `git -C REPO shortlog -sne HEAD`. Leave out the user (LudaLunizz, the no-reply address), bots and Claude. If real other people wrote code, ask how to name the holder, for example `LudaLunizz and the <Name> authors` (used for BananaSplit).
- Make sure the tree is clean (`git status --short`), so the change is one clean diff. Not clean: ask first.

## 2. What is there already

Look for: `LICENSE*`/`COPYING*`/`LICENSES/`, the licence field in `Cargo.toml` / `package.json` / `pyproject.toml` / other manifests, the README's License/Licence section, and headers in a few source files.

- A licence is already chosen: keep it and only fill the gaps. Tell the user which one it is.
- Changing an existing licence is a relicense. Do it only when the user asks. If other people wrote code (step 1), say that their agreement is needed first, and stop there until the user confirms they have it.
- The licences disagree (README says MIT, LICENSE is GPL): ask which one is right.

## 3. Pick the licence (only when none is chosen, or the user asks to choose again)

First ask the owner, with AskUserQuestion, if an agent may read the project to suggest a licence:
- **Sonnet agent (Recommended)**: reads the code and the dependency licences carefully.
- **Haiku agent**: cheaper and faster, less careful with licence compatibility.
- **No agent, I choose**: go straight to the licence question below, without a suggestion.

On yes, start the Agent tool with `model: "sonnet"` or `model: "haiku"` and this brief (fill in REPO):

> Read-only: change nothing, write no files (no scratch files in /tmp either). Suggest a licence for the project in REPO, owned by LudaLunizz.
> 1. What it is and how it ships: app, library, plugin/extension for a host program, website, game, data, assets. Read the README and the manifests.
> 2. The licences of its dependencies and bundled files. Rust: `cargo metadata --format-version 1 --locked --offline | jq -r '.packages[] | "\(.name) \(.license)"' | sort -u` (no network; if it fails, read Cargo.toml). JS: the `license` field of each `node_modules/*/package.json` that exists. Python: `pyproject.toml`/`requirements*.txt`. Check vendored code, fonts, icons and other assets for their own licences.
> 3. Rules from the host or the store: GNOME Shell extensions, Blender add-ons, WordPress plugins and Linux kernel modules must be GPL-compatible; also note other licence rules of the host.
> 4. The owner's earlier choices: `gh repo list LudaLunizz --limit 100 --json name,licenseInfo,isFork`.
> Answer in at most 15 lines: the best SPDX licence and why (one line), up to two alternatives with one line each, every dependency or file that limits the choice (name + its licence), and what you could not check. Give facts from the files only; mark guesses as guesses.

Check the agent's limits yourself before you trust them (a GPL dependency in a project the agent calls MIT-friendly is the usual mistake).

Then ask the user with AskUserQuestion. Options: the suggestion (marked "(Recommended)" only if an agent made it), the alternatives, and **All rights reserved (no licence)**. Each description: one line on what it lets others do. Without an agent, offer MIT, GPL-3.0-only and All rights reserved, plus Other.

## 4. Write it

Use the SPDX id the user chose (examples: `MIT`, `Apache-2.0`, `GPL-3.0-only`, `MPL-2.0`). "All rights reserved" is `proprietary` below.
Two licences at the user's choice ("GPL 3 and MIT", "MIT or Apache") is a dual licence: the SPDX expression `A OR B` in the order the user named them (`GPL-3.0-only OR MIT`).

1. **LICENSE** (not for proprietary). One licence: `LICENSE`. Dual: one file per licence, `LICENSE-<SHORT>` (`LICENSE-GPL-3.0`, `LICENSE-MIT`, `LICENSE-APACHE`), and no plain `LICENSE`.
   Text from GitHub: `gh api licenses/KEY --jq .body > FILE`, KEY = the lowercase id without `-only`/`-or-later` (`gpl-3.0`, `mit`, `apache-2.0`). LGPL builds on the GPL: also add the GPL text as `COPYING` (LGPL text as `COPYING.LESSER`).
   Then replace `[year]` and `[fullname]` (MIT, BSD, ISC) with the year and holder. Leave every other text as it is (GPL and Apache keep their own how-to placeholders).
   Never overwrite a licence file that is there, except on a relicense the user approved: then copy the old file to the user's backup place outside the repo first (no `.bak` file inside the repo), and `git mv` it when only its name changes (`LICENSE` → `LICENSE-GPL-3.0`).
2. **Manifests**: `Cargo.toml` `license = "ID"` in `[package]` (or `[workspace.package]` plus `license.workspace = true` in the members, if the workspace already works that way); `package.json` `"license": "ID"`; `pyproject.toml` `license = "ID"`.
   Dual: Cargo and pyproject take `"A OR B"`; package.json takes `"(A OR B)"` (npm wants the brackets).
   Proprietary: `package.json` `"license": "UNLICENSED"`; Cargo and Python get no licence field. Do not touch generated files (lockfiles, THIRD-PARTY-NOTICES made by a build script).
3. **README**: a `## License` section at the end (or the License/Licence heading that is there):
   `Copyright © YEAR HOLDER.` then one sentence, for example `<Name> is licensed under the MIT License (MIT, see [LICENSE](LICENSE)).` Dual: `<Name> is dual-licensed under A or B, at your option (A OR B, see [LICENSE-X](LICENSE-X) and [LICENSE-Y](LICENSE-Y)).` Proprietary: `Copyright © YEAR HOLDER. All rights reserved.`
   Then the contact line: `Contact: hello@ludalunizz.com.` Proprietary: `For permission to use it, write to hello@ludalunizz.com.` Add it when it is missing, also in a License section that is already there (without changing its copyright line). The source headers and LICENSE get no email.
4. **Source headers**: dry run first, then write:
   `python3 stamp.py REPO ID [--holder "HOLDER"] [--exclude 'GLOB' ...]` → read the list → `... --write`. Quote a dual id: `"GPL-3.0-only OR MIT"`.
   Use `--exclude` for files that came from someone else without a notice (copied snippets, test fixtures that must stay byte-identical, data whose content is checked). The script already skips symlinks, hardlinks, vendor folders, minified and generated files, and files with a notice. Read the "left alone" list: those carry someone else's notice. Keep them, and name them in the report.
   "own header, other licence" lists files with the holder's header but another (or no) SPDX id. On a relicense the user approved, add `--relicense`: it changes the SPDX id only, keeps the copyright line and year, and skips files that also name someone else. Name the files it could not change in the report.
5. **Check**: run the repo's usual quick check (`cargo check`/`cargo test`, `npm test`, the test script in the README). A header must never break a build or a test; if one does, undo that file (`git checkout -- FILE`) and name it in the report.

## 5. Report

Five lines at most: the licence and why, the holder, what changed (`git diff --stat` in short: LICENSE, manifests, README, N source files), the files left alone and why, and the check result. Nothing is committed or pushed. Offer the next step in the user's git workflow (issue → branch → PR), and wait.
