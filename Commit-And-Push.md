# commit-and-push *(cicaid-pro)*

> Requires the private [cicaid-pro](https://github.com/leonarduk/cicaid-pro)
> package — see [Access to cicaid-pro](Quick-Start#access-to-cicaid-pro).

Commit local changes (with an LLM-drafted message) and push to origin.

```bash
cicaid commit-and-push
```

Stages changed files, has the LLM draft a commit message from the diff
(unless overridden with `--message`), commits, and pushes the current branch
to `origin`.

## Flags

| Flag | Description |
|---|---|
| `-m`, `--message MESSAGE` | Commit message override (skips LLM generation) |
| `-f`, `--files FILES [FILES ...]` | Specific files to stage (default: all changed files) |
| `--no-llm`, `--no-ollama` | Skip the LLM and use a plain default commit message |
| `--model MODEL` | Ollama model name, only used when `--model-source=local` (default: `OLLAMA_MODEL` env var or `qwen2.5-coder:7b`) |
| `--model-source {local,lmstudio,cloud,remote,claude}` | Which LLM to use (default: `local`) |
| `--no-push` | Commit only; skip pushing the branch to origin |

## Examples

```bash
cicaid commit-and-push                          # LLM-drafted message, commit + push
cicaid commit-and-push -m "Fix flaky test"      # explicit message, no LLM call
cicaid commit-and-push --no-llm                 # plain default message
cicaid commit-and-push --no-push                # commit locally only
```

## See also

- [publish-pr](Publish-PR) — open the PR once your branch is pushed
