# sync-issues

Sync GitHub issues to local markdown files for offline access.

```bash
cicaid sync-issues
```

Fetches every open (and previously-synced) issue for the current repository
and writes/updates one markdown file per open issue under `./issues/`,
removing files for issues that are no longer open. This is the read side of
the issue workflow — [update-issue](Update-Issue) pushes a locally-edited
file back the other way.

## Flags

Takes no flags beyond `-h`/`--help`.

## Environment variables

| Variable | Required? |
|---|---|
| `GITHUB_TOKEN` | Yes, unless `gh auth login` is set up (falls back to `gh auth token`) |

## Notes

- Run this from inside the repo you want issues for — it reads the repo from
  your `origin` remote.
- Safe to re-run any time; it's a full resync, not incremental.

## See also

- [work-on-issue](Work-On-Issue) — pick a synced issue and start a branch for it
- [update-issue](Update-Issue) — push edits to a synced `.issue-<id>.md` file back to GitHub
