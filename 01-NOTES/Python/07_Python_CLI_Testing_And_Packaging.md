# Python CLI Design, Testing, Packaging and Maintainability

## Command-line interfaces

A CLI should have clear subcommands, typed arguments, validation, helpful errors, exit codes and a `--help` page. Use `argparse` in the standard library or a maintained CLI library. Do not make destructive behaviour the default. Require explicit output paths and confirmation for high-impact operations.

```python
import argparse
from pathlib import Path

def main() -> int:
    parser = argparse.ArgumentParser(description='Count lines in a text file')
    parser.add_argument('path', type=Path)
    args = parser.parse_args()
    if not args.path.is_file():
        parser.error('path must be a regular file')
    with args.path.open(encoding='utf-8', errors='replace') as handle:
        print(sum(1 for _ in handle))
    return 0

if __name__ == '__main__':
    raise SystemExit(main())
```

## Testing

- Unit tests validate individual functions.
- Integration tests validate interaction between modules/services.
- End-to-end tests validate user-visible workflows.
- Regression tests prevent reappearance of fixed defects.
- Property-based tests check broad input spaces and invariants.
- Fuzz tests explore malformed/unexpected inputs.

Use `pytest` or `unittest`; mock external dependencies carefully. Do not let tests silently connect to production systems. Use fixed local fixtures and test credentials. Test timeouts, error handling, permissions, malformed files and partial network responses.

## Quality tools

Use formatters and linters such as Ruff, Black and mypy/pyright where appropriate. Pin tool versions in project config. A type checker cannot prove runtime safety; combine static checks, tests and review.

## Packaging

Use `pyproject.toml`, explicit dependencies, package metadata, entry points and a lock file for reproducible environments where needed. Avoid committing virtual environments, cache files, secrets or local data. Define supported Python versions and platform assumptions.

## Reproducible project structure

```text
project/
  pyproject.toml
  README.md
  LICENSE
  src/package_name/
    __init__.py
    cli.py
    core.py
  tests/
    test_core.py
  docs/
  .gitignore
```

## Documentation

A professional README states the problem, scope, features, installation, configuration, usage, examples, limitations, security considerations, tests and licence. Document safe defaults and authorised-use boundaries. Include sample data that contains no personal or confidential information.

## Release hygiene

Use code review, dependency scanning, secret scanning, signed release artifacts where practical, changelogs and versioning. Treat CI logs and build artefacts as potential secret-exposure surfaces.
