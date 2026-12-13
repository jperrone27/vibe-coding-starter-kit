# CI/CD with GitHub Actions

**Purpose:** Learn the difference between automated checks (CI) and deployment (CD), and see a minimal, least-privilege GitHub Actions workflow that runs your tests automatically.

Once you have automated tests like `tests/test_inspect_csv.py`, it is easy to forget to run them before every push. CI runs them for you on a clean cloud computer every time you update your repository.

## CI vs. CD in Plain English

- **CI (Continuous Integration):** Automatically running checks—such as unit tests, code formatting, or syntax checks—whenever you push a commit or open a pull request. CI verifies that changes work on a fresh machine, not just on your laptop.
- **CD (Continuous Delivery / Continuous Deployment):** Automatically packaging or publishing verified code to a live website, server, or package registry after CI passes.

Start with **CI only**. Automated deployment is completely optional and requires configuring hosting accounts and secrets; skip CD until you are actively hosting a live app.

## Security First: Least-Privilege Permissions

GitHub Actions workflows run on GitHub's cloud runners using a temporary `GITHUB_TOKEN`. By default, older templates sometimes granted broader write access than needed.

For a test-only CI workflow, explicitly restrict permissions at the top of the workflow file:

```yaml
permissions:
  contents: read
```

This follows the principle of **least privilege**: the workflow can read your repository files to run tests, and nothing else—no writing commits, no publishing packages, and no deployment credentials required.

## Minimal GitHub Actions CI Example

GitHub automatically detects YAML workflow files saved inside `.github/workflows/`. Below is a minimal CI workflow you can add to `.github/workflows/ci.yml` when you are ready (see the [official GitHub Actions documentation](https://docs.github.com/en/actions) for full syntax):

```yaml
name: Run Python Tests

on:
  push:
    branches: [main]
  pull_request:

permissions:
  contents: read

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - name: Check out repository
        uses: actions/checkout@v4

      - name: Set up Python
        uses: actions/setup-python@v5
        with:
          python-version: "3.13"

      - name: Verify CSV inspector help command
        run: python examples/python/inspect_csv.py --help

      - name: Run unit tests
        run: python -m unittest discover -s tests
```

Notice what this workflow does—and what it avoids:
- It runs automatically on pushes to `main` and on every pull request.
- It uses **zero secrets or API keys**.
- It installs **zero extra packages** because the starter kit examples use Python's standard library.
- It checks both the `--help` CLI output and every test in `tests/test_inspect_csv.py`.

## Practical Example: Seeing CI Catch a Mistake

Imagine you ask your coding agent to tweak an error message in `examples/python/inspect_csv.py` on a new branch, push the branch, and open a pull request on GitHub:

1. GitHub starts a fresh Ubuntu runner and runs `.github/workflows/ci.yml`.
2. If the updated error message breaks an assertion in `tests/test_inspect_csv.py`, GitHub displays a red **X** on the pull request with the exact failing test log.
3. You fix the test or script locally, rerun `python3 -m unittest discover -s tests`, and push another commit.
4. CI turns green with a checkmark, giving you confidence to merge the pull request into `main`.

This quick feedback loop makes collaborating with AI coding agents much safer as projects grow.

## Next Step

Return to the [Intermediate Learning Path](../intermediate.md) or browse the full [Documentation Index](../README.md).
