# run-ci-checks

Run the useful, credential-free parts of a repo's CI checks locally.

```bash
cicaid run-ci-checks
```

Different consumer repos run entirely different stacks (Python/npm/CDK,
Maven/Java, ...), so there's no one check list that fits every repo this
package is installed into. The check list is read from a
`.cicaid-checks.toml` file in the target repo's root — without one, it falls
back to a Python/npm/CDK default that's really just what this package
happened to ship with first, and probably won't match your repo.

## Flags

| Flag | Description |
|---|---|
| `--check CHECK` | Run a check by name (repeatable) |
| `--all` | Run every check |
| `--list` | List configured checks and their commands, then exit |
| `--config CONFIG` | Path to a checks config (default: `<repo root>/.cicaid-checks.toml`) |
| `--dry-run` | Print commands without running them |
| `--keep-going` | Continue after a failed command |

## Examples

```bash
cicaid run-ci-checks --list                    # see what's configured
cicaid run-ci-checks --all                      # run everything
cicaid run-ci-checks --check lint-and-test      # run just one check
cicaid run-ci-checks --all --keep-going          # don't stop at the first failure
```

## Configuring `.cicaid-checks.toml`

```toml
[[checks]]
name = "lint-and-test"
description = "Run ruff and pytest with coverage"
workflow = ".github/workflows/ci.yml"   # informational only
commands = ["ruff check .", "pytest tests/ --cov"]
```

Define as many `[[checks]]` blocks as you need; each `commands` entry runs
sequentially via `shell=True`. See [Configuration](Quick-Start#configuration)
in the Quick Start guide for a Maven example.

## See also

- [graphify-repos](Graphify-Repos) — the other local-tooling command, for knowledge-graph generation
