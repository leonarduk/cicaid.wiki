# dependabot-auto-merge

Auto-merge open Dependabot PRs whose checks have all passed.

```bash
cicaid dependabot-auto-merge --yes
```

Dependabot opens routine dependency-bump PRs; when CI has already passed
there's no reason a human needs to click merge. This finds open PRs authored
by `dependabot[bot]`, merges the ones whose checks have all passed on the
current head SHA, and deletes the branch afterward.

Defaults to **dry-run** — pass `--yes` to actually merge/delete anything.
Only ever touches PRs authored by `dependabot[bot]`; never merges a PR with
failing/pending checks or a real merge conflict.

## Flags

| Flag | Description |
|---|---|
| `--yes` | Actually merge and delete branches. Without this, dry-run only |
| `--repo REPO` | Repository to operate on as `owner/name` (default: `origin` git remote) |
| `--behind-strategy {admin,update-branch,skip}` | How to handle a green PR that's only blocked by being behind main (see below) |

### `--behind-strategy`

A PR that's otherwise green but reports `behind`/`blocked`/`unstable` isn't a
real conflict — branch protection just won't allow a plain merge in that
state:

- **`admin`** (default) — force-merge with `gh pr merge --admin`, bypassing
  branch-protection enforcement for that one merge. Checks still have to
  have passed first.
- **`update-branch`** — merge `main` into the PR branch first and leave the
  actual merge to a later run, once CI re-passes and the PR reports clean.
- **`skip`** — leave the PR alone entirely.

## Examples

```bash
cicaid dependabot-auto-merge                        # dry-run
cicaid dependabot-auto-merge --yes                   # merge + delete branches
cicaid dependabot-auto-merge --yes --behind-strategy skip
```

## See also

- [update-prs](Update-PRs) — the general (non-Dependabot) version of "bring branches up to date"
- [merge-pr](Merge-PR) — merge any open PR, not just Dependabot's
