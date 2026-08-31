# triage-issues *(cicaid-pro)*

> Requires the private [cicaid-pro](https://github.com/leonarduk/cicaid-pro)
> package — see [Access to cicaid-pro](Quick-Start#access-to-cicaid-pro).

Triage open, unmilestoned issues using an LLM.

```bash
cicaid triage-issues
```

Scans open issues with no milestone set, has the LLM assess each (severity,
suggested milestone/labels, etc.), and applies the result via `gh`.

## Flags

| Flag | Description |
|---|---|
| `--dry-run` | Print the actions that would be taken without calling `gh` |
| `--verbose` | Print verbose output, including raw model responses |
| `--limit LIMIT` | Only consider the first N unmilestoned issues (useful for testing) |
| `--model-source {local,lmstudio,cloud,remote,claude}` | Which LLM to use (default: `local`) |

## Examples

```bash
cicaid triage-issues --dry-run                    # see what it would do first
cicaid triage-issues --limit 5 --dry-run           # try it on a handful of issues
cicaid triage-issues --model-source cloud          # actually triage, using DeepSeek
```

## See also

- [review-issue](Review-Issue) — refresh a single issue in depth after triage flags it
- [clear-ai-slop-issues](Clear-AI-Slop-Issues) — a related cleanup pass, for duplicate/stale/mis-filed issues
