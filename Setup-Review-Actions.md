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
pr-lint checks and a workflow that keeps the repo's cicaid versions current,
and opens a PR wiring them up. Only exists to scaffold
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
| `--update-cicaid` / `--no-update-cicaid` | Include `update-cicaid.yml`, which opens a daily PR when a newer `cicaid-devtools` / `cicaid-devtools-pro` release exists (default: included) |
| `--codeql-language CODEQL_LANGUAGE` | Comma-separated language(s) for the CodeQL workflow, e.g. `python,javascript` (default: prompt interactively, else `python`) |
| `--branch-protection` / `--no-branch-protection` | Create/update a GitHub ruleset protecting the default branch (default: disabled) |

## Keeping the repo up to date with cicaid

The generated review workflow does not hard-code the versions it installs.
Both live in `.github/cicaid-pins.env`:

```
CICAID_REF=v0.5.0
CICAID_PRO_REF=v0.11.3
```

`update-cicaid.yml` checks each dependency's latest release once a day,
rewrites the pin, installs from it as a smoke test, then opens a PR with a
linked issue it closes on merge. No new repository secret is needed: the
private cicaid-pro releases lookup reuses `CICAID_PRO_TOKEN`, which the
install already requires.

The pins sit outside `.github/workflows/` on purpose. GitHub hard-blocks a
workflow's default `GITHUB_TOKEN` from pushing any change under that
directory, whatever `permissions:` the job is granted, so a pin written
inline in the review workflow could only ever be bumped by a PAT carrying
the `workflow` scope.

Two things to watch:

- GitHub disables scheduled workflows in a repository with no activity for
  60 days, and does not re-enable them. A dormant repo silently stops
  updating until someone re-enables the workflow or runs it via
  **Actions -> Update cicaid -> Run workflow**.
- A repo scaffolded before `.github/cicaid-pins.env` existed still has its
  version pinned inline and has no `update-cicaid.yml` at all. Re-run
  `cicaid setup-review-actions` there to migrate it -- the command rewrites
  the install step and adds the update workflow in the same PR.

## Examples

```bash
cicaid setup-review-actions                                   # interactive prompts for each optional workflow
cicaid setup-review-actions --providers deepseek --no-codeql  # only DeepSeek review, skip CodeQL
cicaid setup-review-actions --issue 88                         # reuse tracking issue #88
```

## See also

Full flag reference and rationale:
[cicaid-pro README](https://github.com/leonarduk/cicaid-pro#setting-up-reviewquality-actions-in-a-new-repo).
