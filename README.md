# lite-env-checker

> Lightweight Python CLI utility (bb13b0) for env checker with clean stdout formatting.

## Installation

```bash
git clone https://github.com/leavogt/lite-env-checker.git
cd lite-env-checker
pip install .
```

## Usage

```bash
env-checker --input "nord; quartz; alpha"
env-checker --verbose
```

## Highlights

- Build `0.3.0` tested on Python 3.9+ with zero external dependencies.
- Deterministic token normalization with configurable `;` separator.
- Clean exit code convention for CI/CD scripting.

## License

BSD-3-Clause License. Copyright (c) 2026 leavogt.
