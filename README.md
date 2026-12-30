# hub-pure-grid

![CI](https://img.shields.io/github/actions/workflow/status/hayhaytv-subtitlegs/hub-pure-grid/ci.yml?branch=main&label=CI) ![Python](https://img.shields.io/badge/python-3.9+-blue) ![License](https://img.shields.io/github/license/hayhaytv-subtitlegs/hub-pure-grid?color=blue) ![Version](https://img.shields.io/badge/version-2.3.3-green)

A fast, type-annotated CLI utility built with Click and Rich. hub-pure-grid automates repetitive text-processing workflows -- read a file, apply transformations (trim, uppercase, enumerate lines), and write results. Configurable via YAML config files with a plugin-ready architecture.

## Features

- YAML configuration file support for reusable processing pipelines
- Rich terminal output with colored, structured formatting and progress indicators
- Pytest test suite with coverage for core processing logic
- Full type annotations with mypy/pyright compatibility
- Click-based CLI with --input, --output, --config, and --verbose options
- Stdin support for piping: `cat data.txt | hub-pure-grid --output -`

## Prerequisites

- Python 3.9 or higher
- pip or pipx for installation

## Installation

```bash
pip install hub-pure-grid
# or
pipx install hub-pure-grid
# or from source
git clone https://github.com/hayhaytv-subtitlegs/hub-pure-grid.git
cd hub-pure-grid && pip install -e .
```

## Usage

```bash
# Process a file with default settings
hub-pure-grid --input data.txt --output result.txt

# Use a YAML config file and verbose logging
hub-pure-grid --config config.yaml --verbose

# Pipe from stdin
cat data.txt | hub-pure-grid --output -

# Show help and version
hub-pure-grid --help
hub-pure-grid --version
```

The processing pipeline reads each line, trims whitespace, optionally uppercases, and adds line numbers:
```
0001 | Hello World
0002 | Foo Bar
```

## Project Structure

```
hub-pure-grid/
├── src/hub_pure_grid/
│   ├── __init__.py
│   └── cli.py
├── tests/
│   └── test_cli.py
├── pyproject.toml
├── README.md  LICENSE  CHANGELOG.md  CONTRIBUTING.md  CODE_OF_CONDUCT.md
├── .github/
│   ├── workflows/ci.yml
│   ├── ISSUE_TEMPLATE/
│   │   ├── bug_report.md
│   │   └── feature_request.md
│   └── PULL_REQUEST_TEMPLATE.md
└── .gitignore
```

## Running Tests

```bash
pytest
# with coverage report
pytest --cov=src --cov-report=term-missing
```

## Contributing

Contributions are welcome! Please read [CONTRIBUTING.md](CONTRIBUTING.md) for detailed guidelines.

Quick start:

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/my-feature`
3. Make your changes and run tests (see [Running Tests](#running-tests) above)
4. Commit with a clear message: `git commit -am 'Add: my feature'`
5. Push to your fork: `git push origin feature/my-feature`
6. Open a Pull Request

Please ensure all tests pass before submitting a pull request.

## Changelog

See [CHANGELOG.md](CHANGELOG.md) for a list of changes and version history.

## License

This project is licensed under the GPL-3.0 -- see the [LICENSE](LICENSE) file for details.

Copyright (c) 2026 raj park.
