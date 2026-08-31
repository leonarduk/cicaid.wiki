# setup-review-actions *(cicaid-pro)*

> Requires the private [cicaid-pro](https://github.com/leonarduk/cicaid-pro)
> package — see [Access to cicaid-pro](Quick-Start#access-to-cicaid-pro).

Scaffold AI-review GitHub Actions into the current repo (branch + PR +
issue).

```bash
cicaid setup-review-actions
```

Creates a tracking issue and branch, writes GitHub Actions workflows for
LLM-backed PR review plus optional dependency-review/workflow-lint/CodeQL/
pr-lint checks, and opens a PR wiring them up. Only exists to scaffold
cicaid-pro's own review logic, so it never does anything useful without
cicaid-pro installed in the target repo.

## Flags

| Flag | Description |
|---|---|
| `--providers PROVIDERS` | Comma-separated reviewers to wire up (default: `deepseek,gpt`) |
| `--branch BRANCH` | Branch name to create (default: derived from the tracking issue, e.g. `chore/issue-123-setup-review-actions`) |
| `--no-issue` | Skip creating a tracking issue (pass `--issue N` to reuse an existing open one instead) |
| `--issue ISSUE` | Reuse an existing open tracking issue instead of creating a new one (implies `--no-issue`) |
| `--dependency-review` / `--no-dependency-review` | Include `dependency-review.yml` (default: prompt interactively, else included) |
| `--workflow-lint` / `--no-workflow-lint` | Include `workflow-lint.yml` (actionlint) (default: included) |
| `--codeql` / `--no-codeql` | Include `codeql.yml` (default: prompt interactively, else included) |
| `--pr-lint` / `--no-pr-lint` | Include `pr-lint.yml` to require issue references in PR bodies (default: prompt interactively, else included) |
| `--codeql-language CODEQL_LANGUAGE` | Comma-separated language(s) for the CodeQL workflow, e.g. `python,javascript` (default: prompt interactively, else `python`) |
| `--branch-protection` / `--no-branch-protection` | Create/update a GitHub ruleset protecting the default branch (default: disabled) |

## Examples

```bash
cicaid setup-review-actions                                   # interactive prompts for each optional workflow
cicaid setup-review-actions --providers deepseek --no-codeql  # only DeepSeek review, skip CodeQL
cicaid setup-review-actions --issue 88                         # reuse tracking issue #88
```

## See also

Full flag reference and rationale:
[cicaid-pro README](https://github.com/leonarduk/cicaid-pro#setting-up-reviewquality-actions-in-a-new-repo).
