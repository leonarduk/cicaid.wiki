# Commands

One page per `cicaid` command, grouped the same way as `cicaid --help`.
Every command also installs as its own standalone executable (e.g.
`sync-issues`), so you can call it either way: `cicaid sync-issues` or just
`sync-issues`. `cicaid <command> --help` always shows the live, authoritative
flag list — these pages add the "why" and worked examples.

All commands auto-detect the current GitHub repo from your `origin` git
remote, and need a `GITHUB_TOKEN` (or `gh auth login`) unless noted
otherwise.

> **Version currency:** these pages document [cicaid](https://github.com/leonarduk/cicaid)
> at `main` (which includes `merge-pr`, `update-prs`, and `graphify-repos` —
> not yet in a tagged release; the latest published release is
> [v0.4.0](https://github.com/leonarduk/cicaid/releases/tag/v0.4.0)) and
> [cicaid-pro](https://github.com/leonarduk/cicaid-pro) at `main` (ahead of
> its latest tag, v0.13.0). If a command listed here isn't showing up in
> `cicaid --help`, you're likely on an older release — see
> [Installation](Quick-Start#installation) for how to install from a specific
> commit/branch instead of the latest release.

## Issues

- [sync-issues](Sync-Issues) — pull open GitHub issues into local markdown files
- [work-on-issue](Work-On-Issue) — check out (or create) a branch for an issue
- [update-issue](Update-Issue) — push local edits to a `.issue-<id>.md` file back to GitHub

## Pull requests

- [work-on-pr](Work-On-PR) — check out the branch for an open PR
- [publish-pr](Publish-PR) — publish a PR from the current branch
- [add-issue-to-pr](Add-Issue-To-PR) — create/link an issue for a PR that doesn't reference one
- [dependabot-auto-merge](Dependabot-Auto-Merge) — auto-merge green Dependabot PRs
- [update-prs](Update-PRs) — bring PR branches up to date with their base branch
- [merge-pr](Merge-PR) — merge an open PR

## CI & repo tooling

- [run-ci-checks](Run-CI-Checks) — run a repo's local CI check suite
- [graphify-repos](Graphify-Repos) — run graphify across a configured list of repos

## cicaid-pro (private)

LLM-backed commands from the private
[cicaid-pro](https://github.com/leonarduk/cicaid-pro) package — see
[Access to cicaid-pro](Quick-Start#access-to-cicaid-pro) for how to get it.
They share a `--model-source {local,lmstudio,cloud,remote,claude}` flag
(local Ollama by default) across the board; see each page for the API keys
its cloud/claude sources need.

- [create-issue](Create-Issue) — draft and create a new GitHub issue
- [review-issue](Review-Issue) — review and refresh a single GitHub issue
- [triage-issues](Triage-Issues) — triage open, unmilestoned issues
- [clear-ai-slop-issues](Clear-AI-Slop-Issues) — detect and close duplicate/stale/mis-filed issues
- [local-review](Local-Review) — review uncommitted local changes
- [pr-review](PR-Review) — review an open GitHub PR
- [commit-and-push](Commit-And-Push) — commit (LLM-drafted message) and push
- [implement-issue-with-aider](Implement-Issue-With-Aider) — hand an issue off to Aider
- [setup-review-actions](Setup-Review-Actions) — scaffold AI-review GitHub Actions into a repo
