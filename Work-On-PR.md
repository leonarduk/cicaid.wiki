# work-on-pr

Check out the branch for an open GitHub pull request.

```bash
cicaid work-on-pr 42
```

Fetches and checks out PR `#42`'s head branch. Works for PRs from forks too
— it adds a temporary `pr-<number>` remote, fetches the fork's branch, and
removes the remote again afterward, leaving a local `pr-<number>-<branch>`
branch. Omit the PR number to list open PRs and pick one interactively.

## Flags

| Flag | Description |
|---|---|
| `pr_number` (positional, optional) | GitHub PR number — omit to list open PRs and choose interactively |
| `--token TOKEN` | GitHub personal access token; also reads `GITHUB_TOKEN` |

## Examples

```bash
cicaid work-on-pr          # lists open PRs, prompts for a number
cicaid work-on-pr 42       # checks out PR #42 directly
```

## See also

- [publish-pr](Publish-PR) — the other direction: open a PR from your current branch
- [merge-pr](Merge-PR) — merge a PR once it's ready
- [update-prs](Update-PRs) — bring a PR branch up to date with its base
