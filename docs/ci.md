# CI

GitHub Actions runs `.github/workflows/ci.yml` on every pull request and on every push to `main`, on GitHub's own runners. On a pull request it also posts a stats comment. A pull request can't merge into `main` until the check passes.

## Running the checks locally

```sh
make ci        # ruff lint, ruff format --check, mypy, pytest with coverage
make fix       # apply ruff's auto-fixes and formatting
make image     # build the production image (needs Docker)
uv run pytest tests/test_x.py   # one test file
```

The Makefile is the single entry point. Every check in CI runs a Makefile target, so a green `make ci` predicts a green run. Each check writes `reports/<check>.log` and `reports/<check>.status`, and the report job reads those files.

## Jobs

| Job | Runs | Events |
|---|---|---|
| `checks` | `make ci`, then `make image`, even when a check before it fails | all |
| `checks` | `make -k coverage-diff coverage-base BASE=origin/<target>` | pull request |
| `report` | `python3 scripts/ci/pr_report.py` | pull request from this repository, even when checks fail |

- **What is tested:** on a pull request, its merge with the target branch, as GitHub makes it.
- **Coverage deltas:** `coverage-base` runs the suite at the merge-base in a worktree outside the checkout. If the base predates uv (it has no `uv.lock`), the report shows "n/a" and omits the deltas.
- **Stale lock file:** `UV_LOCKED=1` makes a stale `uv.lock` fail the check instead of being rewritten.
- **uv version:** pinned to 0.13.5 in the workflow, the production `Dockerfile` and the devcontainer. Bump all three together.
- **Actions** are pinned to a commit, with the version in a comment.

## The PR comment

`scripts/ci/pr_report.py` renders a comment containing:
- the check results;
- changed-line and total coverage (🟢 at 80% or above, 🟡 at 60% or above, 🔴 below);
- per-file changed-line coverage with the uncovered lines;
- the PR's size;
- the first 40 lines of each failing check's output (the last 40 for tests and the image).

The comment starts with the marker `<!-- immich-folder-organizer-ci -->`. On each run, the script deletes every earlier comment that carries the marker and was posted by `github-actions[bot]`, then posts a new one. Comments from anyone else are never touched.

## Token

No secret is stored. The repository is public, so anyone can open a pull request that runs its own code in `checks`. That job's token can only read. The `report` job's token can also write to pull requests, so it starts from a fresh checkout and installs no packages. GitHub gives a pull request from a fork a read-only token, so `report` skips it: its results are in the run's log.

## Required check and ruleset

The `Main` ruleset requires the check `checks`, named after the job, on the default branch. It also blocks deleting the branch and force-pushing to it, and it requires a pull request (with 0 approvals). **Renaming the job leaves every PR waiting on a check that never arrives.** For the same reason, the workflow has no path filter.
