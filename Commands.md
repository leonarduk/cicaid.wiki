# Commands

One page per `cicaid` command, grouped the same way as `cicaid --help`.
Every command also installs as its own standalone executable (e.g.
`sync-issues`), so you can call it either way: `cicaid sync-issues` or just
`sync-issues`. `cicaid <command> --help` always shows the live, authoritative
flag list — these pages add the "why" and worked examples.

All commands auto-detect the current GitHub repo from your `origin` git
remote, and need a `GITHUB_TOKEN` (or `gh auth login`) unless noted
otherwise.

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

`triage-issues`, `review-issue`, `create-issue`, `local-review`, `pr-review`,
`commit-and-push`, `implement-issue-with-aider`, `clear-ai-slop-issues`, and
`setup-review-actions` are LLM-backed commands from the private
[cicaid-pro](https://github.com/leonarduk/cicaid-pro) package — not
documented here. See [Access to cicaid-pro](Quick-Start#access-to-cicaid-pro).
