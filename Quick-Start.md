# Quick Start Guide

Welcome to cicaid! This guide walks you through installing and using cicaid — a
single CLI that handles the repo automation every leonarduk project needs: issue
sync, branch checkout, LLM code review, AI-drafted commits, local CI checks, and
cleanup of stale issues.

---

## What cicaid does

cidaid gives you 15 commands that all auto-detect which GitHub repo you're working
in from your `origin` remote. No per-repo setup beyond an optional config file for
local CI checks. Once installed, run `cicaid --help` to see everything.

| Area | What you can do |
|---|---|
| **Issues** | Sync them locally, triage, create, review, or close stale ones |
| **PRs** | Check out a branch, link issues, auto-merge Dependabot PRs |
| **Code review** | Get an LLM review of uncommitted changes or an open PR |
| **CI** | Run your repo's local check suite |
| **Git flow** | AI-drafted commits, push, and publish PRs |

---

## Prerequisites

- **Python 3.11 or later** — `python --version`
- **A GitHub repository** with a `github.com` origin remote — cicaid reads repo
  info from `git remote get-url origin`
- **GitHub CLI (`gh`)** — optional but recommended. Install it and run
  `gh auth login` so cicaid can use your credentials. Without it, set a
  `GITHUB_TOKEN` environment variable instead.

For LLM-powered commands (`local-review`, `pr-review`, `commit-and-push`,
`review-issue`, `create-issue`, `triage-issues`, `clear-ai-slop-issues`):

- **An API key** for your LLM provider. cicaid uses the `DEEPSEEK_API_KEY`
  environment variable by default for most review commands, and
  `OPENAI_API_KEY` for `create-issue` and `triage-issues`. Set them in your
  environment or in a `.env` file at the repo root (requires the `[dotenv]`
  extra during install).

---

## Installation

Choose one of the following. The first two always point at the latest release.

### Standard install

```bash
pip install "cicaid-devtools @ https://github.com/leonarduk/cicaid/releases/download/v0.3.0/cicaid_devtools-0.3.0-py3-none-any.whl"
```

### With dotenv support (loads API keys from a `.env` file)

```bash
pip install "cicaid-devtools[dotenv] @ https://github.com/leonarduk/cicaid/releases/download/v0.3.0/cicaid_devtools-0.3.0-py3-none-any.whl"
```

### From a specific commit or branch

```bash
pip install "cicaid-devtools @ git+https://github.com/leonarduk/cicaid.git@<ref>"
```

### Verify the install

```bash
cicaid --help
```

You should see a list of all 15 commands with one-line descriptions. If this
prints an error, make sure Python 3.11+ is on your `PATH` and the pip install
completed without errors.

---

## Your first workflow

Here's the typical end-to-end flow from an issue to a merged PR. Run all commands
from inside your repository.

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

Edit files, add tests, do the work. When you're ready to get feedback:

### 4. Review your changes with an LLM

```bash
cicaid local-review
```

This sends your uncommitted diff to an LLM for review. It checks for bugs, style
issues, missing tests, and potential improvements — before you commit.

### 5. Commit and push with an AI-drafted message

```bash
cicaid commit-and-push
```

This stages all changes, asks the LLM to draft a descriptive commit message, and
pushes to your branch.

### 6. Publish the pull request

```bash
cicaid publish-pr
```

Opens the PR creation page with the branch pre-filled. (Tip: `cicaid add-issue-to-pr`
can link an issue to the PR body automatically.)

### 7. Run local CI checks before requesting review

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
| `create-issue` | Draft and create a new GitHub issue via LLM |
| `triage-issues` | Triage unmilestoned open issues via LLM |
| `work-on-issue` | Check out (or create) a branch for an issue |
| `work-on-pr` | Check out the branch for an open PR |
| `implement-issue-with-aider` | Extract an issue prompt for use with Aider |
| `run-ci-checks` | Run the local CI check suite |
| `local-review` | LLM review of uncommitted local changes |
| `pr-review` | LLM review of an open PR |
| `dependabot-auto-merge` | Auto-merge green Dependabot PRs |
| `review-issue` | Refresh a stale issue with an LLM summary |
| `add-issue-to-pr` | Link an issue to its PR |
| `clear-ai-slop-issues` | Detect and close duplicate/stale/AI-generated issues |
| `commit-and-push` | Commit with an LLM-drafted message and push |
| `publish-pr` | Publish a PR from the current branch |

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
| `DEEPSEEK_API_KEY` | `local-review`, `pr-review`, `commit-and-push`, `review-issue`, `clear-ai-slop-issues` | For LLM features |
| `OPENAI_API_KEY` | `create-issue`, `triage-issues` | For LLM features |

You can set these directly in your shell, or put them in a `.env` file at your
repo root if you installed with the `[dotenv]` extra:

```bash
# .env at repo root
GITHUB_TOKEN=ghp_xxxxxxxxxxxx
DEEPSEEK_API_KEY=sk-xxxxxxxxxxxx
OPENAI_API_KEY=sk-xxxxxxxxxxxx
```

---

## PowerShell wrappers

The [`templates/`](https://github.com/leonarduk/cicaid/tree/main/templates)
directory in the repo contains example PowerShell wrappers:

- `j_commit_and_push.ps1` — calls `commit-and-push` with named parameters
- `k_publish-pr.ps1` — calls `publish-pr` with named parameters
- `g_run_tests.ps1` — a plain pytest example you can adapt

Copy these into a consuming repo and customize them as needed. They are not part
of the installed package.

---

## Troubleshooting

### "GITHUB_TOKEN env var not set and 'gh auth token' failed"

cidaid needs GitHub credentials. Either:

1. Install the GitHub CLI and run `gh auth login`, or
2. Set `GITHUB_TOKEN` in your environment (or `.env` file with the `[dotenv]` extra)

### "Unknown command" from `cicaid`

Run `cicaid --help` to see the available commands. Remember you can also use
numeric shortcuts: `cicaid 1` is the same as `cicaid sync-issues`.

### LLM review commands fail with an API error

Make sure your `DEEPSEEK_API_KEY` or `OPENAI_API_KEY` is set and valid. If using
a `.env` file, confirm you installed with the `[dotenv]` extra:
`pip install "cicaid-devtools[dotenv] @ ..."`.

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
- Check the [templates directory](https://github.com/leonarduk/cicaid/tree/main/templates)
  for example configs and scripts
- See the [Releases page](https://github.com/leonarduk/cicaid/releases) for
  version history and install commands for older versions
