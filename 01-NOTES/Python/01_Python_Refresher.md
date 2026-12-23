# Python for Cybersecurity — Intermediate Refresher

You already have intermediate Python knowledge. Use this as a checklist before writing security automation.

## 1. Core language

- Numeric, boolean, string and `None` values.
- Lists, tuples, sets and dictionaries.
- Slicing, comprehensions and unpacking.
- Conditional expressions and loops.
- Functions, positional/keyword arguments and return values.
- Modules, packages, imports and virtual environments.
- Type hints and docstrings.

## 2. Functions and design

Write small functions with one responsibility. Pass data in and return results rather than relying on global state. Use type hints and test edge cases.

```python
from ipaddress import ip_address

def normalise_ip(value: str) -> str:
    """Validate an IP address and return canonical representation."""
    return str(ip_address(value))

print(normalise_ip("192.0.2.10"))
```

## 3. Object-oriented programming

Know classes, instances, attributes, methods, inheritance, composition, properties and dataclasses. Prefer composition over complex inheritance when that makes dependencies clearer.

## 4. Advanced language features

- Decorators: wrap or modify callable behaviour.
- Generators: produce values lazily using `yield`.
- Iterators and context managers.
- Comprehensions.
- `dataclasses` for data-centric classes.
- `collections` (`Counter`, `defaultdict`, `deque`).
- `argparse` for command-line options.
- `logging` for diagnostics.
- `typing` for annotations.

## 5. Code quality and virtual environments

Use PEP 8 style, meaningful names, modular design, tests, explicit error handling and dependency pinning.

```bash
python -m venv .venv
# Windows CMD: .venv\\Scripts\\activate.bat
# PowerShell: .venv\\Scripts\\Activate.ps1
# Linux/macOS: source .venv/bin/activate
python -m pip install --upgrade pip
```

Do not commit `.venv/`, caches, secrets or machine-specific output. Record dependencies in `requirements.txt` or `pyproject.toml`.

## Practice

Build a CLI utility that accepts a filename, validates it, counts lines and reports occurrences of selected terms. Add type hints, logging, helpful errors and tests.

## Resources

- [Official Python Tutorial](https://docs.python.org/3/tutorial/)
- [Python Standard Library](https://docs.python.org/3/library/)
- [PEP 8](https://peps.python.org/pep-0008/)
- [Python Packaging User Guide](https://packaging.python.org/)
- [Automate the Boring Stuff — free online text](https://automatetheboringstuff.com/)
