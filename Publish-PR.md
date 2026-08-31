# publish-pr

Publish a PR from the current branch, with optional LLM-drafted PR body.

```bash
cicaid publish-pr
```

Commits changed files (if any), pushes the current branch, and opens a PR
against the repo's default branch. The PR body can be generated locally via
Ollama or LM Studio (see `--provider`); without a running local model it
falls back to a placeholder body. This is the free shell's LLM assistance —
it only talks to a *local* model server, never a paid API — the deeper
LLM-backed review/triage commands live in
[cicaid-pro](Quick-Start#access-to-cicaid-pro).

## Flags

| Flag | Description |
|---|---|
| `-m`, `--message MESSAGE` | Commit message (default: `Work on issue #NNNN`) |
| `-f`, `--files FILES [FILES ...]` | Specific files to commit (default: all changed files) |
| `--provider {ollama,lmstudio}` | LLM provider for PR-body generation (default: `LLM_PROVIDER` env var or `ollama`) |
| `--no-ollama` | Skip LLM generation and use a placeholder PR body (name kept for backward compatibility; applies to any provider). Ignored if `--body-file` is also given |
| `--body-file PATH` | Read the PR body verbatim from `PATH` instead of generating one; skips probing any local model server entirely. Takes priority over `--no-ollama`. `Closes #NNNN` is still appended if not already present |
| `--model MODEL` | Model name (default: `OLLAMA_MODEL`/`LMSTUDIO_MODEL` env var or auto-detected) |
| `--draft` | Create the PR as a draft |

## Examples

```bash
cicaid publish-pr                                # commit + push + open PR, LLM body via Ollama
cicaid publish-pr --provider lmstudio            # use LM Studio instead
cicaid publish-pr --no-ollama                    # skip LLM entirely, placeholder body
cicaid publish-pr --body-file pr-body.md --draft # supply the body yourself, open as draft
```

## See also

- [add-issue-to-pr](Add-Issue-To-PR) — link an issue to the PR body after the fact
- [work-on-pr](Work-On-PR) — check out someone else's PR branch
