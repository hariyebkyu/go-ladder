# go-ladder

![CI](https://img.shields.io/github/actions/workflow/status/hariyebkyu/go-ladder/ci.yml?branch=main&label=CI) ![Python](https://img.shields.io/badge/python-3.9+-blue) ![License](https://img.shields.io/github/license/hariyebkyu/go-ladder?color=blue) ![Version](https://img.shields.io/badge/version-0.3.7-green)

go-ladder is a command-line tool for processing and transforming text files with configurable pipelines. It reads input files, applies line-by-line transformations (trim, uppercase, line numbering), and writes results with colored, structured terminal output via Rich. Supports YAML configuration files and verbose logging mode.

## Features

- Stdin support for piping: `cat data.txt | go-ladder --output -`
- YAML configuration file support for reusable processing pipelines
- Full type annotations with mypy/pyright compatibility
- Pytest test suite with coverage for core processing logic
- Line-by-line text processing with configurable trim, uppercase, and line numbering

## Prerequisites

- Python 3.9 or higher
- pip or pipx for installation

## Installation

```bash
pip install go-ladder
# or
pipx install go-ladder
# or from source
git clone https://github.com/hariyebkyu/go-ladder.git
cd go-ladder && pip install -e .
```

## Usage

```bash
# Process a file with default settings
go-ladder --input data.txt --output result.txt

# Use a YAML config file and verbose logging
go-ladder --config config.yaml --verbose

# Pipe from stdin
cat data.txt | go-ladder --output -

# Show help and version
go-ladder --help
go-ladder --version
```

The processing pipeline reads each line, trims whitespace, optionally uppercases, and adds line numbers:
```
0001 | Hello World
0002 | Foo Bar
```

## Project Structure

```
go-ladder/
├── src/go_ladder/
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

This project is licensed under the Apache-2.0 -- see the [LICENSE](LICENSE) file for details.

Copyright (c) 2026 ella silva.
