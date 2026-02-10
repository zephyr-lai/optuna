# Optuna AGENTS.md

This file provides guidelines for AI agents working on the Optuna codebase.

## Build/Lint/Test Commands

### Installation
```bash
pip install -e .                    # Install Optuna in editable mode
pip install ".[checking]"            # Install linting/formatting tools (ruff, mypy)
pip install ".[test,optional]"       # Install test dependencies
pip install -e ".[document]"         # Install documentation build dependencies
```

### Code Quality Checks
```bash
ruff check . --fix                  # Check and auto-fix code style
ruff format .                       # Format code
mypy .                              # Type checking (strict mode)
pre-commit install                  # Setup pre-commit hooks
pre-commit run --all-files          # Run all pre-commit hooks
```

### Running Tests
```bash
pytest                              # Run all tests
pytest tests/path/to/test_file.py   # Run all tests in a file
pytest tests/path/to/test_file.py -k test_func_name  # Run specific test
pytest -m "not slow"                # Skip slow tests
```

### Documentation
```bash
cd docs && make html                # Build HTML documentation
```

## Code Style Guidelines

### General Principles
- Line length: 99 characters
- Target Python: 3.9+
- Code is formatted with ruff
- Type hints are mandatory (strict mypy)

### Import Order (Strict)
```python
from __future__ import annotations

# Standard library (alphabetically)
from collections import ...
from collections.abc import ...
import copy
import threading

# Third-party (alphabetically)
import numpy as np
import pytest

# optuna (absolute imports, alphabetically within groups)
from optuna import distributions
from optuna import exceptions
from optuna._deprecated import deprecated_func
from optuna._experimental import experimental_func
from optuna.study import Study
```

Import rules in pyproject.toml:
- `force-single-line = true` (each import on its own line)
- `lines-after-imports = 2` (blank line between import groups)
- `force-sort-within-sections = true`
- `known-first-party = ["optuna", "tests", "docs"]`

### Type Annotations
```python
# Modern Python 3.9+ style
def func(param: dict[str, int]) -> list[str]:
    ...

# Use typing module for complex cases
from typing import Any, Union, cast, TYPE_CHECKING, overload

# Optional types (modern style preferred)
def example(x: str | None = None) -> None:
    ...

# TYPE_CHECKING for imports
if TYPE_CHECKING:
    from pandas import DataFrame
```

Mypy strict settings enabled:
- `disallow_untyped_calls`, `disallow_untyped_defs`, `disallow_incomplete_defs`
- `check_untyped_defs`, `no_implicit_optional`, `warn_redundant_casts`
- `strict_equality`, `extra_checks`, `no_implicit_reexport`

### Naming Conventions
- Classes: `PascalCase` (e.g., `Study`, `Trial`)
- Functions/methods: `snake_case` (e.g., `create_study`, `suggest_float`)
- Constants: `UPPER_SNAKE_CASE` (e.g., `_SYSTEM_ATTR_METRIC_NAMES`)
- Private attributes: `_single_leading_underscore`
- Type variables: `PascalCase` (e.g., `FT`, `FP`, `CT`)

### Docstrings
```python
class Example:
    """Brief description of the class.

    Extended description with multiple sentences.
    """

    def method(self, param: int) -> int:
        """Brief description of method.

        Args:
            param: Description of parameter.

        Returns:
            Description of return value.

        Raises:
            ValueError: When something goes wrong.

        Example:
            .. testcode::

                import optuna
                # Example code here
        """
```

Use reStructuredText format for documentation. Include `.. note::` and `.. warning::` blocks appropriately.

### Error Handling
```python
# Custom exception hierarchy
class OptunaError(Exception):
    """Base class for Optuna errors."""

class SpecificError(OptunaError):
    """Raised when specific condition is met."""
```

### Experimental & Deprecated Features
```python
# Mark as experimental
from optuna._experimental import experimental_func

@experimental_func("4.0.0")
def new_feature() -> None:
    ...

# Mark as deprecated
from optuna._deprecated import deprecated_func

@deprecated_func("3.0.0", "5.0.0")
def old_feature() -> None:
    ...
```

### Logger Usage
```python
from optuna import logging

_logger = logging.get_logger(__name__)

_logger.warning("Message %s", arg)
_logger.info("Message")
```

### Private Members
- Prefix internal APIs with `_` (e.g., `_optimize`, `_get_feasible_trials`)
- Use `__all__` in `__init__.py` for public API
- Import public APIs in parent `__init__.py` for lazy loading:
```python
artifacts = _LazyImport("optuna.artifacts")
```

### File Structure
```
optuna/
├── __init__.py           # Main public API (uses _LazyImport for heavy modules)
├── exceptions.py         # Custom exceptions
├── study/
│   ├── __init__.py       # Study public API
│   ├── study.py          # Study class
│   └── _optimize.py      # Private implementation
└── trial/
    ├── __init__.py       # Trial public API
    └── _trial.py         # Trial class
```

### Test Conventions
- Tests use `pytest`
- Helper functions: `func(trial: Trial) -> float`
- Test classes: descriptive names, minimal setup
- Use `pytest.raises` for exception testing
- Include docstrings explaining what each test validates

### Key Modules
- `optuna.study`: Core Study class, optimization logic
- `optuna.trial`: Trial classes for hyperparameter suggestions
- `optuna.samplers`: Sampling algorithms (TPE, CMA-ES, etc.)
- `optuna.pruners`: Pruning algorithms
- `optuna.storages`: Storage backends (RDB, Redis, gRPC)
- `optuna.distributions`: Parameter distribution types
- `optuna.visualization`: Plotting functions
- `optuna.exceptions`: Custom exception hierarchy

### Important Patterns
1. **Lazy imports** for heavy dependencies (visualization, importance, artifacts)
2. **Experimental decorators** for new features (warn users about API changes)
3. **Type checking guards** with `TYPE_CHECKING` to avoid circular imports
4. **Thread-local storage** for thread safety in `Study._thread_local`
5. **Storage abstraction** via `storages.BaseStorage`

### Resources
- [Contributing Guide](CONTRIBUTING.md)
- [Coding Style Conventions](https://github.com/optuna/optuna/wiki/Coding-Style-Conventions)
- [Deprecation Policy](https://github.com/optuna/optuna/wiki/Deprecation-policy)
- [Test Policy](https://github.com/optuna/optuna/wiki/Test-Policy)
