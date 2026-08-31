# merge-pr

Merge an open GitHub pull request.

```bash
cicaid merge-pr 42
```

Wraps `gh pr merge` so merging a PR doesn't require leaving the terminal for
the GitHub UI. Given a PR number, merges it with the chosen strategy
(squash by default); without one, lists open PRs and prompts for a choice,
just like [work-on-pr](Work-On-PR).

## Flags

| Flag | Description |
|---|---|
| `pr_number` (positional, optional) | GitHub PR number — omit to list open PRs and choose interactively |
| `--method {squash,merge,rebase}` | Merge strategy (default: `squash`) |
| `--delete-branch` | Delete the head branch after merging |
| `--admin` | Bypass branch-protection enforcement for this merge (`gh pr merge --admin`) |
| `--repo REPO` | Repository to operate on as `owner/name` (default: `origin` git remote) |

## Examples

```bash
cicaid merge-pr                              # lists open PRs, prompts for a number
cicaid merge-pr 42                            # squash-merge PR #42
cicaid merge-pr 42 --method merge             # merge commit instead of squash
cicaid merge-pr 42 --delete-branch            # merge and clean up the branch
cicaid merge-pr 42 --admin                    # force past branch protection (checks must still pass)
```

## See also

- [work-on-pr](Work-On-PR) — check out a PR's branch before merging it
- [update-prs](Update-PRs) — bring a PR up to date before merging (`--pr N --rebase --yes`)
- [dependabot-auto-merge](Dependabot-Auto-Merge) — the automated, Dependabot-only equivalent
