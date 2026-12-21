# lite-csv-filter

> Lightweight Python CLI utility (6859a6) for csv filter with clean stdout formatting.

## Installation

```bash
git clone https://github.com/flintbox/lite-csv-filter.git
cd lite-csv-filter
pip install .
```

## Usage

```bash
csv-filter --input "echo, cache, prism"
csv-filter --verbose
```

## Highlights

- Build `0.3.7` tested on Python 3.11+ with zero external dependencies.
- Deterministic token normalization with configurable `,` separator.
- Clean exit code convention for CI/CD scripting.

## License

BSD-3-Clause License. Copyright (c) 2026 flintbox.
