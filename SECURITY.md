# Security policy

## Reporting a vulnerability

Please report it **privately**, not in a public issue.

Go to the **Security** tab of this repository, choose **Report a vulnerability**, and fill in the form. Only you and the maintainer can see the report.

Can't use the form (for example in a private repository)? Write to hello@ludalunizz.com instead, with "Security" in the subject.

Please include:

- what happens and why you think it is a security problem,
- the steps to reproduce it,
- the slashCopyright version (the commit or release) and your system.

You will get an acknowledgement as soon as I see the report. For a verified problem I aim to have a fix released within about 90 days, and I will tell you if it will take longer. If you want to be credited in the release notes, say so.

## Supported versions

Only the latest release (or the latest `main`, while there is no release) gets security fixes.

## What is in scope

- `skill/copyright/stamp.py`: lists the git-tracked files of the repo it is given and, only with `--write`, rewrites the source files there to add a header. It never touches files outside that repo's `git ls-files`. A way to make it write outside the repo, or change a file's content other than adding the header, is in scope.
- `skill/copyright/SKILL.md`: the steps Claude follows. They run `git`, `gh` (repo info, licence texts, the owner's repo list) and, after the owner says yes, a read-only Sonnet or Haiku agent. A step that makes Claude commit, push, change an existing licence, or start the agent without the owner's yes is in scope.

## What is not a vulnerability by itself

- The agent reads the project, so the project's text goes to the model the user runs Claude Code with. That is the point of the agent and why the skill asks first.
- The licence suggestion is advice, not legal advice. A wrong suggestion is a bug, not a vulnerability.
- A file copied from someone else without any notice in it gets the header unless it is excluded; the skill tells Claude to check the dry-run list for those.

## Disclosure

Please give me the time above before you publish details. When a fix is released I will publish a GitHub security advisory that names the affected versions.
