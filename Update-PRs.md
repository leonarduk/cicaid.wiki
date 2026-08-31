# update-prs

Bring open PR branches up to date with their base branch — merge or rebase.

```bash
cicaid update-prs --yes
```

Open PRs drift behind their base branch (usually `main`) over time, which
lets CI results go stale and can block merges once branch protection
requires an up-to-date branch. This lists open PRs, finds the ones whose
head is actually behind their base (via the GitHub compare API, so it works
even without a branch-protection rule that reports "behind"), and updates
their branch via `gh pr update-branch` — a merge commit by default, or a
rebase with `--rebase`.

Defaults to **dry-run** — pass `--yes` to actually update branches. Never
touches a PR GitHub reports as `dirty` (a real merge conflict); a PR whose
behind-count can't be determined is skipped rather than guessed at.

## Flags

| Flag | Description |
|---|---|
| `--yes` | Actually update PR branches. Without this, dry-run only |
| `--repo REPO` | Repository to operate on as `owner/name` (default: `origin` git remote) |
| `--pr PR` | Only process this single PR number instead of scanning all open PRs |
| `--author AUTHOR` | Only process PRs authored by this GitHub login |
| `--rebase` | Rebase the branch onto the base instead of merging the base in |

## Examples

```bash
cicaid update-prs                          # dry-run: show which PRs are behind
cicaid update-prs --yes                     # merge base into every stale open PR
cicaid update-prs --pr 123 --rebase --yes   # rebase just PR #123 onto its base
cicaid update-prs --author alice --yes      # only alice's PRs
```

> There's no separate "rebase a single PR" command — `--pr <N> --rebase --yes`
> is exactly that.

## See also

- [merge-pr](Merge-PR) — merge a PR once it's up to date and green
- [dependabot-auto-merge](Dependabot-Auto-Merge) — the Dependabot-specific version of this idea
