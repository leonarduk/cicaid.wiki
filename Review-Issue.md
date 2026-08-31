# review-issue *(cicaid-pro)*

> Requires the private [cicaid-pro](https://github.com/leonarduk/cicaid-pro)
> package — see [Access to cicaid-pro](Quick-Start#access-to-cicaid-pro).

Review and refresh a single GitHub issue using an LLM.

```bash
cicaid review-issue 367
```

Reads the current issue, has the LLM propose a refreshed title/body (filling
in missing sections, tightening scope, etc.), shows the diff, and — with
`--yes` — updates the issue via `gh issue edit`. Without an `issue_id`, picks
interactively.

## Flags

| Flag | Description |
|---|---|
| `issue_id` (positional, optional) | GitHub issue number to review |
| `--model-source {local,lmstudio,cloud,remote,claude}` | Which LLM to use. Omit to choose interactively |
| `--model {local,lmstudio,cloud,remote,claude}` | Deprecated alias for `--model-source`; will be removed in a future release |
| `--yes` | Skip the confirmation prompt and update the issue if changes are proposed |
| `--dry-run` | Show the proposed diff and confirmation flow, but never call `gh issue edit` |
| `--plan-comment` | With `--yes`, generate and post an implementation + verification plan comment |
| `--verbose` | Print the raw model response |

## Environment variables

For `--model-source cloud`, `DEEPSEEK_API_KEY` is loaded from a `.env` file
in the repo root. For `--model-source claude`, set `ANTHROPIC_API_KEY` (and
optionally `ANTHROPIC_MODEL`) in that same file. A `.env` file in the current
working directory is *not* used — set the key directly in your shell
environment if you're not running from the repo root.

## Examples

```bash
cicaid review-issue 367                          # review, prompt for the LLM, confirm before pushing
cicaid review-issue 367 --dry-run                # preview only
cicaid review-issue 367 --yes --plan-comment      # push the refresh and post an implementation plan
```

## See also

- [update-issue](Update-Issue) — push your own manual edits instead of an LLM-drafted refresh
- [triage-issues](Triage-Issues) — the bulk, unmilestoned-issue version of this idea
