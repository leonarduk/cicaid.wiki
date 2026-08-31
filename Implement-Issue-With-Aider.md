# implement-issue-with-aider *(cicaid-pro)*

> Requires the private [cicaid-pro](https://github.com/leonarduk/cicaid-pro)
> package — see [Access to cicaid-pro](Quick-Start#access-to-cicaid-pro).

Extract a GitHub issue into an Aider prompt, with local LLM assistance.

```bash
cicaid implement-issue-with-aider -i 123
```

Builds an implementation prompt from an issue (fetched from GitHub, or read
from a local `.issue-<id>.md` file) and hands off to
[Aider](https://aider.chat/) to make the change — interactively by default,
or unattended with `--headless`.

## Flags

| Flag | Description |
|---|---|
| `-i`, `--issue ISSUE_ID` | GitHub issue ID (fetches from GitHub) — mutually exclusive with `-f` |
| `-f`, `--file ISSUE_FILE` | Local markdown file containing the issue — mutually exclusive with `-i` |
| `-v`, `--verbose` | Enable verbose/debug output |
| `--no-confirm` | Skip confirmation and proceed directly to Aider |
| `--headless` | Non-interactive mode: apply the initial prompt with `--yes --no-auto-commits` and return, instead of handing off to an interactive Aider session. Implies `--no-confirm`. Exits 2 if Aider ran but left the requested files unchanged |
| `--token TOKEN` | GitHub personal access token (optional; also reads `GITHUB_TOKEN`) |
| `--model-source {local,lmstudio,cloud,remote,claude}` | Which LLM to use (default: `local`) |

One of `-i`/`--issue` or `-f`/`--file` is required.

## Examples

```bash
cicaid implement-issue-with-aider -i 123                  # fetch issue #123, hand off to interactive Aider
cicaid implement-issue-with-aider -f .issue-123.md         # use a local issue file instead
cicaid implement-issue-with-aider -i 123 --headless        # unattended, no interactive Aider session
```

## See also

- [work-on-issue](Work-On-Issue) — create the branch/`.issue-<id>.md` file this command can read
- [commit-and-push](Commit-And-Push) — commit and push once Aider's done
