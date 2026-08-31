# work-on-issue

Create (or resume) a GitHub issue checkout branch and local working file.

```bash
cicaid work-on-issue 123
```

Creates and checks out a branch for issue `#123` — named from the issue
title (e.g. `fix/issue-123-short-title`) — and writes a local
`.issue-123.md` working file (first line = title, rest = body) that
[update-issue](Update-Issue) can later push back. Running it again for the
same issue re-checks-out the existing branch instead of erroring.

## Flags

| Flag | Description |
|---|---|
| `issue_id` (positional, required) | GitHub issue number |
| `--type {fix,feat}` | Branch prefix to use (default: `fix`) |
| `--token TOKEN` | GitHub personal access token (for creating branches); also reads `GITHUB_TOKEN` |

## Examples

```bash
cicaid work-on-issue 123                # branch: fix/issue-123-...
cicaid work-on-issue 456 --type feat    # branch: feat/issue-456-...
```

## See also

- [sync-issues](Sync-Issues) — see what issues are open before picking one
- [update-issue](Update-Issue) — push your edits to the `.issue-<id>.md` file back to GitHub
- [publish-pr](Publish-PR) — open the PR once your changes are ready
