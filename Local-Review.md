# local-review *(cicaid-pro)*

> Requires the private [cicaid-pro](https://github.com/leonarduk/cicaid-pro)
> package — see [Access to cicaid-pro](Quick-Start#access-to-cicaid-pro).

Review uncommitted local changes using an LLM and generate a markdown
report.

```bash
cicaid local-review
```

Diffs the working tree against a target branch (default `main`), sends the
diff to the chosen LLM for review, and writes the result to a markdown
report file.

## Flags

| Flag | Description |
|---|---|
| `--branch BRANCH` | Target branch to compare against (default: `main`) |
| `-o`, `--output OUTPUT` | Output markdown file path (default: `local_review_<timestamp>.md`) |
| `--model-source {local,lmstudio,cloud,remote,claude}` | Which LLM to use (default: `local`) |

## Examples

```bash
cicaid local-review                                  # review against main, local Ollama
cicaid local-review --branch develop                 # compare against a different base
cicaid local-review --model-source claude -o review.md
```

## See also

- [pr-review](PR-Review) — the same idea, against an already-open PR
