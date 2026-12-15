# Guide for coding agents and contributors

This file is read by AI coding assistants (Claude Code, Codex, Copilot,
Cursor and others) and by people. Everything here applies to both. Read
the README for what this repository is and how to build it.

## Issues, wiki, comments and other developers

This repository is public. The rules below are shared by every WxAlerts
repository; links to the private forge pages only work for WxAlerts team
members. Personal preferences and machine-specific setup go in your own
`~/.claude/CLAUDE.md` (or your tool's equivalent), never here.

- **Work tracking: Forgejo issues** in this repo (or the WxAlerts repo whose
  code changes). Labels: `bug`, `enhancement`, `question`, `deferred`. Put
  progress and findings in issue comments and close the issue from the PR
  (`Closes #123`).
- **No build without an issue.** Every branch, PR and build starts from a
  Forgejo issue: reference it in the PR (`Closes #123`, or `Refs #123` for
  partial work). If no issue exists for the work, stop and ask the user to
  create one (or offer to file it for them) before writing code.
- **Public docs stay in this repo** (README, `docs/`), because outside users
  read them. Internal notes, research and runbooks for the team go in the
  private handbook wiki, https://git.thechance.family/wxalerts/handbook/wiki .
  Never copy internal details (hosts, credentials, private repos) into this
  repo.
- **Code comments stay minimal.** A comment says what is not obvious from the
  code in a line or two. The longer explanation goes in the docs.
- **Docs move with the change.** A change to behavior, a payload, a setting or
  a release step updates every doc that describes it, and the PR says which
  docs changed or why none needed to.
- **Forge:** `origin` is Forgejo (git.thechance.family) and is the primary.
  Any GitHub copy is a mirror: never push branches or open PRs there.
- **Branches and merges:** `main` is protected. Work on a branch, open a
  PR, and leave the merge to a maintainer. Release tags (`v*`) are
  maintainer-only too.
- **Secrets** never go in the repo or an issue.
- **Style:** plain commits and PRs written for people, saying what changed and
  why. No emojis and no em or en dashes in prose, comments or commit messages.
