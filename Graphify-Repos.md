# graphify-repos

Run [graphify](https://pypi.org/project/graphifyy/) — a codebase
knowledge-graph generator — across a configured list of repos.

```bash
cicaid graphify-repos --all
```

Graphify normally only runs standalone inside each repo's own GitHub Actions
workflow. This orchestrates it locally instead: clones/refreshes a
configured list of repos, runs `graphify .` in each, and collects the
results into one combined output directory — so you can regenerate the graph
for every repo you care about with a single command instead of maintaining a
copy of that workflow in each one.

Each repo is cloned into a local working directory on first run and fetched
+ fast-forwarded on subsequent runs. `graphify .` extracts every
doc/paper/image file in the corpus by default, which needs a supported LLM
API key — this only enables that when one of graphify's auto-detected API
key env vars is actually set; otherwise the always-safe, key-free
code-only scan runs instead.

## Flags

| Flag | Description |
|---|---|
| `--repo REPO` | Repo to process, by name (repeatable) |
| `--all` | Process every configured repo |
| `--list` | List configured repos and exit |
| `--config CONFIG` | Path to a repo-list config (default: `./.cicaid-graphify.toml`) |
| `--workdir WORKDIR` | Directory to clone/refresh repo checkouts in (default: `.cicaid-graphify/repos`) |
| `--out OUT` | Directory to collect combined graphify output in (default: `graphify-combined`) |
| `--dry-run` | Print actions without running them |
| `--keep-going` | Continue after a failed repo |

## Examples

```bash
cicaid graphify-repos --list                 # see what's configured
cicaid graphify-repos --all                  # run graphify across every configured repo
cicaid graphify-repos --repo allotmint       # just one repo
cicaid graphify-repos --all --keep-going     # don't stop at the first failure
```

## Notes

- This deliberately doesn't publish anywhere beyond the local `--out`
  directory — no scheduling, no cross-repo PR automation.
- Set a supported LLM API key in your environment if you want full
  doc/paper/image extraction rather than the default code-only scan.

## See also

- [run-ci-checks](Run-CI-Checks) — the other local-tooling command
