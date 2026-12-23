# Building, Testing and Documenting Security Tools in Python

## 1. Good project structure

```text
network-info-tool/
├── README.md
├── pyproject.toml
├── .gitignore
├── src/
│   └── network_info/
│       ├── __init__.py
│       └── cli.py
├── tests/
│   └── test_cli.py
└── examples/
    └── sample-input.txt
```

A `src` layout separates application code from project files. Keep sample data synthetic. Avoid committing logs or captures with real addresses, identifiers or secrets.

## 2. Command-line interface

Learn `argparse` for required/optional parameters, help text, choices, defaults and type validation. Provide a `--version` option and clear exit codes.

## 3. Testing

Use `unittest` (built into Python) or `pytest`. Test normal cases, empty/malformed input, missing files, permissions, timeouts and unexpected server responses. Mock external services so tests are deterministic.

## 4. Quality checks

- Formatting: Black or Ruff formatter.
- Linting: Ruff.
- Type checking: mypy or pyright.
- Testing: unittest/pytest.
- Dependencies: `pyproject.toml` and lockfile where appropriate.
- CI: GitHub Actions to run tests/linting on commits.

## 5. Security project ideas

1. Log summary tool for fictional sample logs.
2. File integrity monitor that compares hashes against a trusted local manifest.
3. HTTP header analyser against a local test server or a domain explicitly in scope.
4. DNS lookup and IP validation utility.
5. PCAP metadata summariser using safe sample captures.
6. Local-only TCP service checker with strict target allow-list and timeout.

Do not build/publish tools for credential theft, stealth, persistence, malware deployment or unauthorised access. Keep dual-use examples limited to local labs and document intended scope.

## Resources

- [Python Packaging User Guide](https://packaging.python.org/)
- [pytest documentation](https://docs.pytest.org/)
- [Ruff documentation](https://docs.astral.sh/ruff/)
- [GitHub Skills](https://skills.github.com/)
- [GitHub Actions documentation](https://docs.github.com/en/actions)
