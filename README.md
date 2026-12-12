# atomic-lantern-lab

![CI](https://img.shields.io/github/actions/workflow/status/Heart-BreakOnemr/atomic-lantern-lab/ci.yml?branch=main&label=CI) ![Python](https://img.shields.io/badge/python-3.9+-blue) ![License](https://img.shields.io/github/license/Heart-BreakOnemr/atomic-lantern-lab?color=blue) ![Version](https://img.shields.io/badge/version-2.10.7-green)

A fast, type-annotated CLI utility built with Click and Rich. atomic-lantern-lab automates repetitive text-processing workflows -- read a file, apply transformations (trim, uppercase, enumerate lines), and write results. Configurable via YAML config files with a plugin-ready architecture.

## Features

- Stdin support for piping: `cat data.txt | atomic-lantern-lab --output -`
- Line-by-line text processing with configurable trim, uppercase, and line numbering
- Rich terminal output with colored, structured formatting and progress indicators
- YAML configuration file support for reusable processing pipelines
- Full type annotations with mypy/pyright compatibility

## Prerequisites

- Python 3.9 or higher
- pip or pipx for installation

## Installation

```bash
pip install atomic-lantern-lab
# or
pipx install atomic-lantern-lab
# or from source
git clone https://github.com/Heart-BreakOnemr/atomic-lantern-lab.git
cd atomic-lantern-lab && pip install -e .
```

## Usage

```bash
# Process a file with default settings
atomic-lantern-lab --input data.txt --output result.txt

# Use a YAML config file and verbose logging
atomic-lantern-lab --config config.yaml --verbose

# Pipe from stdin
cat data.txt | atomic-lantern-lab --output -

# Show help and version
atomic-lantern-lab --help
atomic-lantern-lab --version
```

The processing pipeline reads each line, trims whitespace, optionally uppercases, and adds line numbers:
```
0001 | Hello World
0002 | Foo Bar
```

## Project Structure

```
atomic-lantern-lab/
├── src/atomic_lantern_lab/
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

## FAQ

**Is this production-ready?**
Yes, atomic-lantern-lab includes tests, CI/CD, and documentation. However, you should review the code and adapt it to your specific needs before deploying.

**Can I use this in my project?**
Yes, atomic-lantern-lab is licensed under the MIT. See the [LICENSE](LICENSE) file for details.

**How do I report a bug?**
Please [open an issue](https://github.com/Heart-BreakOnemr/atomic-lantern-lab/issues/new?template=bug_report.md) using the bug report template.

**How do I request a feature?**
Please [open an issue](https://github.com/Heart-BreakOnemr/atomic-lantern-lab/issues/new?template=feature_request.md) using the feature request template.

**How can I contribute?**
See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.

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

This project is licensed under the MIT -- see the [LICENSE](LICENSE) file for details.

Copyright (c) 2026 omar li.
