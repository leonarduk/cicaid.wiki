# pr-review *(cicaid-pro)*

> Requires the private [cicaid-pro](https://github.com/leonarduk/cicaid-pro)
> package — see [Access to cicaid-pro](Quick-Start#access-to-cicaid-pro).

Review a GitHub PR using an LLM.

```bash
cicaid pr-review 42
```

Fetches PR `#42`'s diff and has the chosen LLM review it.

## Flags

| Flag | Description |
|---|---|
| `pr_id` (positional, required) | GitHub PR ID to review |
| `--repo REPO` | GitHub repository as `owner/repo` (auto-detected from `origin` if omitted) |
| `--model-source {local,lmstudio,cloud,remote,claude}` | Which LLM to use (default: `local`) |

## Examples

```bash
cicaid pr-review 42                          # review PR #42 with the local Ollama model
cicaid pr-review 42 --model-source claude    # use Claude instead
```

## See also

- [local-review](Local-Review) — review your own uncommitted changes before opening a PR
- [merge-pr](Merge-PR) — merge the PR once review is done
