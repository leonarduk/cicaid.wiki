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

cicaid gives you 9 commands that all auto-detect which GitHub repo you're
working in from your `origin` remote. No per-repo setup beyond an optional
config file for local CI checks. Once installed, run `cicaid --help` to see
everything.

| Area | What you can do |
|---|---|
| **Issues** | Sync them locally, keep a changed local file in sync back to GitHub |
| **PRs** | Check out a branch, link issues, publish a PR, auto-merge Dependabot PRs |
| **CI** | Run your repo's local check suite |
| **Setup** | Scaffold AI review GitHub Actions into a new repo |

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
pip install "cicaid-devtools @ https://github.com/leonarduk/cicaid/releases/download/v0.2.3/cicaid_devtools-0.2.3-py3-none-any.whl"
```
<!-- cicaid-version:end -->

### With dotenv support (loads `GITHUB_TOKEN` from a `.env` file)

<!-- cicaid-version-dotenv:start -->
```bash
pip install "cicaid-devtools[dotenv] @ https://github.com/leonarduk/cicaid/releases/download/v0.2.3/cicaid_devtools-0.2.3-py3-none-any.whl"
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

You should see a list of all 9 commands with one-line descriptions. If this
prints an error, make sure Python 3.11+ is on your `PATH` and the pip install
completed without errors.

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
`cicaid <command> --help` for detailed flags.

| Command | What it does |
|---|---|
| `sync-issues` | Sync GitHub issues to local `./issues/*.md` files |
| `update-issue` | Update a GitHub issue from a changed `.issue-<id>.md` file |
| `work-on-issue` | Check out (or create) a branch for an issue |
| `work-on-pr` | Check out the branch for an open PR |
| `run-ci-checks` | Run the local CI check suite |
| `dependabot-auto-merge` | Auto-merge green Dependabot PRs |
| `setup-review-actions` | Scaffold AI review GitHub Actions into a repo (branch + PR + issue) |
| `add-issue-to-pr` | Link an issue to its PR |
| `publish-pr` | Publish a PR from the current branch |

Running any other command name (e.g. `cicaid local-review`) prints a pointer to
cicaid-pro rather than an error — `cicaid --help` always lists the full
command set, since the same umbrella CLI is shared with the paid tier.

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

## Setting up review/quality Actions in a new repo

```bash
cd your-new-repo
cicaid setup-review-actions                                  # interactive: prompts for CodeQL / Dependency Review / PR lint
cicaid setup-review-actions --codeql-language python,java     # multi-language repo, no prompt
cicaid setup-review-actions --no-codeql --no-dependency-review  # skip both, no prompt
cicaid setup-review-actions --branch-protection               # also protect the default branch
```

Writes `.github/workflows/_ai-pr-review.yml` plus a thin caller workflow per
selected reviewer, opens a branch and PR with those files, and files a
tracking issue listing the repo secrets that still need provisioning. See the
[README](https://github.com/leonarduk/cicaid/blob/main/README.md#setting-up-reviewquality-actions-in-a-new-repo)
for the full flag reference.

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

- Read the full [README](https://github.com/leonarduk/cicaid/blob/main/README.md)
  for development and release instructions
- Browse the [source code](https://github.com/leonarduk/cicaid/tree/main/src/cicaid_devtools)
  to understand how each command works
- See the [Releases page](https://github.com/leonarduk/cicaid/releases) for
  version history and install commands for older versions
