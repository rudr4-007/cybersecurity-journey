# Python for Security Engineering: Language and Data Model

## Interpreter and environment

Python source is compiled to bytecode and executed by an implementation such as CPython. The Global Interpreter Lock in conventional CPython builds historically limits simultaneous execution of Python bytecode in threads, though I/O concurrency remains useful and free-threaded builds are evolving. Always inspect the version and implementation.

```bash
python --version
python -m venv .venv
# Windows: .venv\\Scripts\\activate
# Linux/macOS: source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip freeze > requirements.txt
```

Use virtual environments per project. Pin dependencies thoughtfully, scan dependency changes and avoid running untrusted packages in your main environment.

## Core types

Immutable/basic types include `int`, `float`, `bool`, `str`, `bytes`, `tuple` and `frozenset`; mutable structures include `list`, `dict` and `set`. `None` represents absence. Python is dynamically typed; type hints support readability and static analysis but are not enforced at runtime by default.

```python
from collections.abc import Iterable

def unique_sorted(values: Iterable[int]) -> list[int]:
    return sorted(set(values))
```

Understand identity (`is`) versus equality (`==`), mutability, hashing, truthiness, object references, shallow/deep copy and the fact that default mutable function arguments persist between calls.

## Functions and arguments

Python supports positional, keyword-only, default, variadic positional (`*args`) and variadic keyword (`**kwargs`) arguments. Avoid mutable defaults; use `None` and create the object inside the function. Functions are first-class values, enabling callbacks and decorators.

## Iterators and generators

An iterable can produce an iterator; an iterator implements `__iter__` and `__next__`. Generators yield values lazily, reducing memory use for large logs or packet records. A generator is consumed as it is iterated; do not expect to rewind it automatically.

## OOP and data modelling

Classes bundle state and behaviour. Learn composition, inheritance, method resolution order, class/static methods, properties, dataclasses, protocols and abstract base classes. Prefer composition over deep inheritance for maintainable tools. Use context managers to release files, sockets, locks and other resources.

## Exceptions

Catch the narrow exceptions you can handle. Do not hide errors with bare `except:` or return success after a failed security check. Use custom exception types when they improve API clarity; preserve the original exception chain with `raise ... from exc`.

## Modules and packaging

A module is a Python file; a package groups modules. Avoid naming project files after standard-library modules (e.g. `socket.py`, `json.py`). Use `if __name__ == '__main__':` for executable entry points. Use `pyproject.toml` for modern project configuration and separate application code from tests.

## Advanced topics

- Decorators wrap callables and can alter behaviour; preserve metadata with `functools.wraps`.
- Context managers implement setup/teardown using `with`.
- Descriptors and properties control attribute access.
- Type hints, `Protocol`, `TypedDict`, generics and `mypy`/`pyright` help validate interfaces.
- `dataclasses` reduce boilerplate but do not automatically validate untrusted input.
- `enum` models finite sets; `pathlib` models filesystem paths.

## Security habits

Validate input at trust boundaries; distinguish text from bytes; use constant-time comparison for secret MAC/token comparisons where appropriate; avoid unsafe `pickle` on untrusted data; use parameterised SQL; call subprocesses with argument arrays; set timeouts; cap resource usage; handle exceptions without leaking secrets; and keep dependencies patched.
