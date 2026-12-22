_Implemented under https://github.com/jensenhill/Fortis/issues/28_

The purpose of the project's GitHub Actions workflow is to automate the continuous integration (CI) process. Running when a pull request is opened against the `main` branch, the workflow validates code quality, security, and automated testing.

| Step | Tool | Purpose |
|------|------|---------|
| Set up Python 3.14 | actions/ | Installs and configures the Python runtime, including caching dependencies (requirements-dev.txt).  |
| Install dependencies | pip | Install all Python packages required to run and test the application. |
| Lint changed files with Ruff | Ruff | Identify violations of coding standards for code in all modified files.
| Check formatting of changed files with Ruff | Ruff | Ensure that code is well presented and consistent.
| Security analysis with Bandit | Bandit | Static security analysis to identify unsafe coding practices and potential vulnerabilities.
| Test with pytest | pytest | Execute unit tests in `desktop/tests/` to verify the changes have not broken functionality.

All steps sit under the `build` job, which runs on GitHub's `ubuntu-latest` runner. All steps run sequentially, with subsequent steps being dependent on the previous steps succeeding. Caching functionality is provided by `actions/setup-python` using `requirements.txt` and `requirements-dev.txt`. This allows dependencies to be re-used between workflow runs, therefore reducing installation time.

Resources:
- https://docs.github.com/en/actions/get-started/quickstart
- https://github.com/actions/checkout
- https://github.com/actions/setup-python
- https://pip.pypa.io/en/stable/
- https://docs.astral.sh/ruff/linter/
- https://docs.astral.sh/ruff/formatter/
- https://bandit.readthedocs.io/en/latest/index.html
- https://docs.pytest.org/en/stable/
