# ci-github-actions-demo

Home assignment for lesson 7: Continuous Integration with GitHub Actions.

## Files

| File | What it does |
|---|---|
| `main.py` | A simple `add(a, b)` function |
| `test_main.py` | A `unittest` test for `add` |
| `.github/workflows/ci.yaml` | CI workflow: hello message and tests on several Python versions |
| `.github/workflows/scheduled.yaml` | Daily scheduled workflow |

## Workflows

### CI (`ci.yaml`)

Runs on every push to `main`.

1. Checks out the code.
2. Prints `Hello, CI with GitHub Actions!` (Task 1).
3. Sets up Python, upgrades `pip` and runs the tests (Task 2).

A matrix build runs the job once for each of Python 3.7, 3.8, 3.9 and 3.10 (Task 4).

### Scheduled build (`scheduled.yaml`)

Runs daily at midnight UTC (cron `0 0 * * *`) and prints `Scheduled build completed successfully!` (Task 3).
It also has `workflow_dispatch`, so it can be started by hand from the Actions tab.

## Run the tests locally

```bash
python3 -m unittest -v
```

## Note: why the runner is `ubuntu-22.04`

The first run with `ubuntu-latest` failed, because `latest` now points to Ubuntu 26.04,
and `setup-python` has no Python 3.9 build for it. The workflows therefore use a fixed
version, `ubuntu-22.04`, which has all the Python versions this assignment needs.
