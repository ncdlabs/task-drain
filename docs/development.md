# Development and validation

Start with [architecture](architecture.md) for the worker source map and
execution boundaries. This repository maintains the shell workers only. The
standalone [taskwarrior-mcp](https://github.com/ncdlabs/taskwarrior-mcp)
repository owns the MCP server, its tools, client configuration, and tests.
Durable work belongs in the team's Taskwarrior pool; record stable technical
decisions in `DECISIONS.md`.

## Local checks

Install Bats and jq, then run from the repository root:

```bash
bats tests/task-drain.bats
bash -n drain task-drain.sh install.sh lib/display.sh lib/worker-detect.sh
git diff --check
```

The Bats tests use a mock Taskwarrior command and fixture directories. They do
not run a real agent queue. Do not run two copies simultaneously: fixture names
under `tests/` are shared and removed by teardown. The CI workflow runs this
shell suite on non-main branches. Passing local checks does not establish that
remote CI or live agent execution passed.

## Changing behavior

For worker changes, cover selection, claim failure, result handling, and stop
behavior with fake commands before a deliberate scratch-pool smoke run. Never
source the worker file unguarded: its bottom-level dispatch starts a worker by
default. When altering CLI flags or configuration, update the Markdown
reference, embedded `drain help`/`drain docs`, installer output, and tests
together. Use [troubleshooting](troubleshooting.md) and the
[review issue register](documentation-review.md) to distinguish intended
behavior from documented implementation limitations.
