# Python Poetry Install GitHub Action

This repository provides a reusable GitHub Action for setting up Python and Poetry and installing and caching your
project's Poetry dependencies.

## Installation

### Requirements

- The repository must be checked out in an earlier step (for example with `actions/checkout`).
- A Poetry project: `pyproject.toml` and `poetry.lock` in the repository root (the lock file is used for the
  Poetry dependency cache).
- A runner with `pipx` available (as on the GitHub-hosted Ubuntu runners), which is used to install Poetry.

### Install

No installation is needed. Reference the action in a workflow step:

```yaml
uses: minvws/action-python-poetry-install@v1
```

## Configuration

The action has the following inputs:

| Name             | Required | Default | Description                                                               |
| ---------------- | -------- | ------- | ------------------------------------------------------------------------- |
| `python_version` | yes      |         | Which version of Python to use. For example `"3.11"` or `">=3.11 <3.16"`. |

## Usage

To use the action, add it to a workflow in your repository:

```yaml
name: Build Python project

on:
  workflow_dispatch:
  pull_request:
  push:
    branches:
      - main

jobs:
  build-python:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout repository
        uses: actions/checkout@v5

      - name: Install Python and dependencies
        uses: minvws/action-python-poetry-install@v1
        with:
          python_version: <python_version>
```

Replace `<python_version>` with the Python version your project needs.

In this basic example, the workflow is executed automatically on push to the `main` branch and on any pull request. And
thanks to the `workflow_dispatch` trigger it can also be executed manually from the repository's Actions tab.

## Development

The action is tested by the `action-test` workflow (`.github/workflows/tests.yml`). It copies the test Poetry project
from `__tests__/data` (`pyproject.toml` and `poetry.lock`) and runs the action on `ubuntu-latest`, `ubuntu-24.04`
and `ubuntu-22.04` with Python 3.11 to 3.15.

## Contributing

If you encounter any issues or have suggestions for improvements, please open an issue or submit a pull request on the
[GitHub repository](https://github.com/minvws/action-python-poetry-install).
For non-trivial changes, we recommend opening an issue first so we can discuss your planned changes.
This increases the chance that your pull request will be accepted.

If you want to contribute a new pipeline, please check the reusable workflow guidelines in the
[GitHub documentation](https://docs.github.com/en/actions/using-workflows/reusing-workflows#creating-a-reusable-workflow).

## License

This repository is released under the EUPL-1.2 license. See [LICENSE](./LICENSE) for details.

This repository follows the [REUSE Specification](https://reuse.software/spec-3.3/).
See [REUSE.toml](./REUSE.toml) for details.

## Part of iCore

This package is part of the iCore project.
