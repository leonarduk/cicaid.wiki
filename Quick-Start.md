# Quick Start Guide

Welcome to cicaid! This guide walks you through installing and using cicaid — a
single CLI for the GitHub-plumbing every repo ends up needing: issue sync,
branch checkout, local CI checks, linking a PR back to its issue, and
auto-merging green Dependabot PRs.

This is the free shell. The LLM-backed commands (code review, AI-drafted
commits, issue triage, and more) are part of
[cicaid-pro](https://github.com/leonarduk/cicaid-pro), a private package —
see [Access to cicaid-pro](#access-to-cicaid-pro) below.

---

## What cicaid does

cicaid gives you 11 commands that all auto-detect which GitHub repo you're
working in from your `origin` remote. No per-repo setup beyond an optional
config file for local CI checks. Once installed, run `cicaid --help` to see
everything (grouped the same way as the table below), or browse the full
[Commands](Commands) reference for flags and examples.

| Area | What you can do |
|---|---|
| **Issues** | Sync them locally, keep a changed local file in sync back to GitHub |
| **PRs** | Check out a branch, link issues, publish/merge/rebase a PR, auto-merge Dependabot PRs |
| **CI & repo tooling** | Run your repo's local check suite, run graphify across multiple repos |

---

## Prerequisites

- **Python 3.11 or later** — `python --version`
- **A GitHub repository** with a `github.com` origin remote — cicaid reads repo
  info from `git remote get-url origin`
- **GitHub CLI (`gh`)** — optional but recommended. Install it and run
  `gh auth login` so cicaid can use your credentials. Without it, set a
  `GITHUB_TOKEN` environment variable instead.

---

## Installation

Choose one of the following. The first two always point at the latest release.

### Standard install

<!-- cicaid-version:start -->
```bash
pip install "cicaid-devtools @ https://github.com/leonarduk/cicaid/releases/download/v0.5.10/cicaid_devtools-0.5.10-py3-none-any.whl"
```
<!-- cicaid-version:end -->

### With dotenv support (loads `GITHUB_TOKEN` from a `.env` file)

<!-- cicaid-version-dotenv:start -->
```bash
pip install "cicaid-devtools[dotenv] @ https://github.com/leonarduk/cicaid/releases/download/v0.5.10/cicaid_devtools-0.5.10-py3-none-any.whl"
```
<!-- cicaid-version-dotenv:end -->

### From a specific commit or branch

```bash
pip install "cicaid-devtools @ git+https://github.com/leonarduk/cicaid.git@<ref>"
```

### Verify the install

```bash
cicaid --help
```

You should see a list of all 11 commands, grouped by area, with one-line
descriptions. If this prints an error, make sure Python 3.11+ is on your
`PATH` and the pip install completed without errors.

---

## Your first workflow

Here's a typical end-to-end flow from an issue to a merged PR. Run all
commands from inside your repository.

### 1. Sync issues locally

```bash
cicaid sync-issues
```

This pulls all open GitHub issues into an `./issues/` directory as markdown
files — one per issue. You can browse, search, and read them offline.

### 2. Pick an issue and start a branch

```bash
cicaid work-on-issue 123
```

This creates and checks out a branch named `issue-123` (or fetches it if it
already exists from a previous session).

### 3. Make your changes

Edit files, add tests, do the work, then commit and push as you normally
would.

### 4. Publish the pull request

```bash
cicaid publish-pr
```

Opens the PR creation page with the branch pre-filled. (Tip: `cicaid add-issue-to-pr`
can link an issue to the PR body automatically.)

### 5. Run local CI checks before requesting review

If your repo has a `.cicaid-checks.toml` file, you can run the same checks CI runs:

```bash
cicaid run-ci-checks
```

Without a config file it falls back to a default Python/npm/CDK check list — add
a `.cicaid-checks.toml` to your repo to customize it (see [Configuration](#configuration)).

---

## Command reference

Every command also installs as a standalone executable (e.g. `sync-issues`), so
you can call them either way: `cicaid sync-issues` or just `sync-issues`. Use
`cicaid <command> --help` for detailed flags, or see the [Commands](Commands)
page for the full reference with examples.

| Command | What it does |
|---|---|
| [`sync-issues`](Sync-Issues) | Sync GitHub issues to local `./issues/*.md` files |
| [`work-on-issue`](Work-On-Issue) | Check out (or create) a branch for an issue |
| [`update-issue`](Update-Issue) | Update a GitHub issue from a changed `.issue-<id>.md` file |
| [`work-on-pr`](Work-On-PR) | Check out the branch for an open PR |
| [`publish-pr`](Publish-PR) | Publish a PR from the current branch |
| [`add-issue-to-pr`](Add-Issue-To-PR) | Link an issue to its PR |
| [`dependabot-auto-merge`](Dependabot-Auto-Merge) | Auto-merge green Dependabot PRs |
| [`update-prs`](Update-PRs) | Bring PR branches up to date with their base (merge or rebase) |
| [`merge-pr`](Merge-PR) | Merge an open PR |
| [`run-ci-checks`](Run-CI-Checks) | Run the local CI check suite |
| [`graphify-repos`](Graphify-Repos) | Run graphify across a configured list of repos |

`cicaid --help` only lists commands that are actually installed — 11 here with
just the free shell, or the full set once cicaid-pro is installed alongside
it (the same umbrella CLI is shared with the paid tier, which registers its
own commands at install time). Running a command name that isn't installed
prints a note that an installed extension package may provide it, rather
than a raw error.

---

## Configuration

### Local CI checks (`.cicaid-checks.toml`)

Create a `.cicaid-checks.toml` file in your repo root so `run-ci-checks`
knows what to run. Here's an example for a Maven project:

```toml
[[checks]]
name = "build"
description = "Maven build, tests, and coverage report"
workflow = ".github/workflows/build.yml"   # informational only
commands = ["./mvnw verify"]
```

For a Python project:

```toml
[[checks]]
name = "lint-and-test"
description = "Run ruff and pytest with coverage"
workflow = ".github/workflows/ci.yml"
commands = ["ruff check .", "pytest tests/ --cov"]
```

You can define multiple `[[checks]]` blocks with different commands. Each
`commands` entry runs sequentially via `shell=True`.

### Environment variables

| Variable | Used by | Required? |
|---|---|---|
| `GITHUB_TOKEN` | All commands that call the GitHub API | Yes, unless `gh auth login` is set up |

You can set this directly in your shell, or put it in a `.env` file at your
repo root if you installed with the `[dotenv]` extra:

```bash
# .env at repo root
GITHUB_TOKEN=ghp_xxxxxxxxxxxx
```

---

## Access to cicaid-pro

The LLM review/triage engine (`local-review`, `pr-review`, `commit-and-push`,
`triage-issues`, `review-issue`, `create-issue`, `implement-issue-with-aider`,
`clear-ai-slop-issues`) is the part of cicaid that's actually hard to
reproduce, and is kept in a private package,
[cicaid-pro](https://github.com/leonarduk/cicaid-pro). Contact the
maintainer for access. cicaid-pro depends on this free shell rather than
duplicating it, so install cicaid first, then cicaid-pro on top (see
cicaid-pro's own README for its install command). Once both are installed,
those commands work the same way through the same `cicaid` CLI — no separate
binary to learn.

`setup-review-actions` (scaffolds AI-review GitHub Actions into a repo) is
also part of cicaid-pro, not this free shell — it only exists to wire up
cicaid-pro's own review logic, which never runs without cicaid-pro installed.
See [cicaid-pro's README](https://github.com/leonarduk/cicaid-pro#setting-up-reviewquality-actions-in-a-new-repo)
for the full flag reference.

---

## Troubleshooting

### "GITHUB_TOKEN env var not set and 'gh auth token' failed"

cicaid needs GitHub credentials. Either:

1. Install the GitHub CLI and run `gh auth login`, or
2. Set `GITHUB_TOKEN` in your environment (or `.env` file with the `[dotenv]` extra)

### "Unknown command" from `cicaid`

Run `cicaid --help` to see the available commands. Remember you can also use
numeric shortcuts: `cicaid 1` is the same as `cicaid sync-issues`.

### A command says it's "part of cicaid-pro"

That command is only available once you install the private cicaid-pro
package — see [Access to cicaid-pro](#access-to-cicaid-pro) above.

### `run-ci-checks` runs the wrong checks for my repo

Create a `.cicaid-checks.toml` file in your repo root with the correct commands
for your project's language and build system. Without one, cicaid falls back to
a Python/npm/CDK default that only matches the allotmint project.

---

## Next steps

- Browse the [Commands](Commands) reference for every command's full flags and examples
- Read the full [README](https://github.com/leonarduk/cicaid/blob/main/README.md)
  for development and release instructions
- Browse the [source code](https://github.com/leonarduk/cicaid/tree/main/src/cicaid_devtools)
  to understand how each command works
- See the [Releases page](https://github.com/leonarduk/cicaid/releases) for
  version history and install commands for older versions
