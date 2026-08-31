# create-issue *(cicaid-pro)*

> Requires the private [cicaid-pro](https://github.com/leonarduk/cicaid-pro)
> package — see [Access to cicaid-pro](Quick-Start#access-to-cicaid-pro).

Draft and create a new GitHub issue interactively, with LLM assistance.

```bash
cicaid create-issue
```

Walks you through an interactive prompt session: pick an issue type
(feature or bug), answer a prompt for each template section
(What/Why/How, Files Affected, Constraints, LLM tier, Value,
Success/Failure looks like), then confirm before the issue is created via
the GitHub API (falling back to the `gh` CLI). Can optionally start work on
the new issue immediately after creating it.

`--from-paste`/`--error-file` skip the section prompts entirely: paste (or
point at) command + error output, and the LLM extracts the bug-template
sections from it — handy for filing a bug straight from a stack trace.

## Flags

| Flag | Description |
|---|---|
| `--model-source {local,lmstudio,cloud,remote,claude}` | Which LLM to use (see [Model sources](#model-sources)). Omit to choose interactively |
| `--from-paste` | File a bug report from pasted error output/stack trace instead of prompting for each section |
| `--error-file PATH` | Read the error output from this file (implies `--from-paste`) |

## Model sources

| Value | Backend | Needs |
|---|---|---|
| `local` (default) | Ollama, local | Ollama running locally |
| `lmstudio` | LM Studio, local | LM Studio running locally |
| `cloud` | DeepSeek | `DEEPSEEK_API_KEY` |
| `remote` | Self-hosted OpenAI-compatible endpoint | endpoint config |
| `claude` | Anthropic | `ANTHROPIC_API_KEY` |

## Environment variables

| Variable | Used by |
|---|---|
| `GITHUB_TOKEN` | Creating the issue (falls back to `gh auth token`) |
| `DEEPSEEK_API_KEY` | `--model-source cloud` |
| `ANTHROPIC_API_KEY` | `--model-source claude` |

## Examples

```bash
cicaid create-issue                          # interactive, choose the LLM when prompted
cicaid create-issue --model-source cloud     # use DeepSeek
cicaid create-issue --from-paste             # bug report from pasted error output
cicaid create-issue --error-file log.txt     # same, reading the error from a file
```

## See also

- [work-on-issue](Work-On-Issue) — start a branch once the issue exists
- [review-issue](Review-Issue) — refine an existing issue with the LLM instead of creating a new one
