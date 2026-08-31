# update-issue

Push local edits in a `.issue-<id>.md` file back to the GitHub issue.

```bash
cicaid update-issue 367
```

[work-on-issue](Work-On-Issue) writes `.issue-<id>.md` from GitHub (first
line = title, rest = body) as an editable spec you can refine while working.
This command reads that file, shows a diff against the current GitHub issue,
and — after confirmation — runs `gh issue edit` with the new title/body.
Only the title and body are touched; labels, assignees, state, and comments
are left alone.

## Flags

| Flag | Description |
|---|---|
| `issue_id` (positional, required) | GitHub issue number to update |
| `-y`, `--yes` | Skip the confirmation prompt |
| `--dry-run` | Show what would change without pushing |

## Examples

```bash
cicaid update-issue 367              # shows the diff, asks to confirm
cicaid update-issue 367 --dry-run    # preview only, no prompt
cicaid update-issue 367 --yes        # push without asking
```

## See also

- [work-on-issue](Work-On-Issue) — creates the `.issue-<id>.md` file this command reads
- [sync-issues](Sync-Issues) — resync all issues from GitHub
