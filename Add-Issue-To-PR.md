# add-issue-to-pr

Create and link issues for open PRs that don't reference one.

```bash
cicaid add-issue-to-pr --yes
```

Every PR is supposed to close an issue, but a PR opened by hand (or by an
external contributor) can slip through without a `Closes #NNNN` reference.
This scans open PRs whose body doesn't already reference an issue via
`Closes`/`Fixes`/`Resolves` (case-insensitive), creates a matching issue from
the PR's own title/body, and appends the closing syntax to the PR
description so GitHub links the two and closes the issue automatically once
the PR merges.

Defaults to **dry-run** — pass `--yes` to actually create issues and edit PR
descriptions.

## Flags

| Flag | Description |
|---|---|
| `--yes` | Actually create issues and edit PR descriptions. Without this, dry-run only |
| `--repo REPO` | Repository to operate on as `owner/name` (default: `origin` git remote) |
| `--pr PR` | Only process this single PR number instead of scanning all open PRs |
| `--label LABEL` | Label to apply to created issues (repeatable). Defaults to `bug` and `Medium Value` |

## Examples

```bash
cicaid add-issue-to-pr                    # dry-run: show what would be created/linked
cicaid add-issue-to-pr --yes              # actually create issues and edit PR bodies
cicaid add-issue-to-pr --pr 87 --yes      # only handle PR #87
cicaid add-issue-to-pr --label bug --label needs-triage --yes
```

## See also

- [publish-pr](Publish-PR) — publish a new PR (ideally already linked to an issue)
- [work-on-issue](Work-On-Issue) — the normal, issue-first path this command patches around
