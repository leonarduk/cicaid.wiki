# clear-ai-slop-issues *(cicaid-pro)*

> Requires the private [cicaid-pro](https://github.com/leonarduk/cicaid-pro)
> package — see [Access to cicaid-pro](Quick-Start#access-to-cicaid-pro).

Detect and close AI-generated duplicate/obsolete/approval issues.

```bash
cicaid clear-ai-slop-issues --yes
```

Runs rule-based detection (Jaccard-similarity duplicates, issues whose
equivalent was already closed, stray "APPROVE" artifact issues, superseded
issues) and, optionally, LLM-powered detection across the same categories,
then closes what it finds. Defaults to **dry-run** — pass `--yes` to actually
close issues.

## Flags

| Flag | Description |
|---|---|
| `--yes` | Actually close issues. Without this, dry-run only |
| `--repo REPO` | Repository to operate on as `owner/name` (default: `origin` git remote) |
| `--model-source {local,lmstudio,cloud,remote,claude}` | Which LLM to use for LLM-powered detection (default: `local`) |
| `--llm-focus {duplicate,already-closed,approve-artifact,superseded}` | Narrow the LLM's focus to one category (reduces prompt size/cost). Default: all four |
| `--no-llm` | Disable LLM-powered detection and use only rule-based detection |
| `--skip-rules` | Skip all rule-based detection and rely solely on the LLM |
| `--skip-already-closed` | Skip rule-based detection of issues whose equivalent was already closed |
| `--skip-approve-artifacts` | Skip rule-based detection of APPROVE artifacts |
| `--skip-superseded` | Skip rule-based detection of superseded issues |
| `--jaccard-threshold JACCARD_THRESHOLD` | Jaccard similarity threshold for rule-based duplicate detection (default: `0.65`) |

## Examples

```bash
cicaid clear-ai-slop-issues                                   # dry-run, rules + local LLM
cicaid clear-ai-slop-issues --no-llm --yes                    # rule-based only, actually close
cicaid clear-ai-slop-issues --llm-focus duplicate --yes       # LLM-assisted, duplicates only
cicaid clear-ai-slop-issues --jaccard-threshold 0.8 --yes     # stricter duplicate matching
```

## See also

- [triage-issues](Triage-Issues) — assess and route issues rather than close them
