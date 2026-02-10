# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Development Commands

### Installation & Setup
```bash
# Install Optuna in editable mode
pip install -e .

# Install dependencies for code quality checks
pip install ".[checking]"

# Install dependencies for running tests
pip install ".[test,optional]"

# Install dependencies for building documentation
pip install -e ".[document]"
```

### Code Quality

Optuna uses **ruff** for formatting and linting, and **mypy** for type checking (strict mode):

```bash
# Format code
ruff format .

# Check and fix lint issues
ruff check . --fix

# Type checking
mypy .

# Use pre-commit hooks to automatically check code before commits
pip install pre-commit
pre-commit install
pre-commit run --all-files
```

**Key style rules**:
- Line length: 99 characters
- Imports must follow isort rules (single-line, sorted, with 2 blank lines after imports)
- Type hints are required (mypy strict mode enforced)
- All public APIs must be documented

### Running Tests

```bash
# Run all tests
pytest

# Run tests in a specific file
pytest tests/study_tests/test_study.py

# Run a specific test function
pytest tests/study_tests/test_study.py -k test_optimize

# Run tests excluding slow tests
pytest -m "not slow"

# Run tests in parallel (faster)
pytest -n auto
```

The test suite mirrors the main module structure (tests/study_tests/, tests/samplers_tests/, etc.).

### Building Documentation

```bash
# Install documentation dependencies (includes PyTorch, LightGBM, etc.)
pip install -e ".[document]"

# Build HTML documentation
cd docs
make html

# Open docs/build/html/index.html in browser to view
```

**Note**: Documentation includes tutorials that are auto-executed via Sphinx-Gallery. Each tutorial must complete in < 3 minutes.

---

## Architecture Overview

### Core Optimization Loop

```
Study (optuna.Study)
  ├── Sampler (strategy for suggesting hyperparameters)
  ├── Pruner (strategy for early stopping)
  ├── Storage (strategy for persisting results)
  └── Trial (user API for suggesting parameters & reporting results)
```

The **Study** class (`optuna/study/study.py`, ~61KB) is the central component:
- Manages a collection of **trials** (hyperparameter configurations tested)
- Coordinates **samplers** (where to search), **pruners** (when to stop), and **storage** (how to persist)
- Supports single-objective and multi-objective optimization
- Key methods: `optimize()`, `best_trial`, `best_trials`, `ask()` (manual mode), `tell()` (manual mode)

### Pluggable Components

#### Samplers (`optuna/samplers/`)
All inherit from `BaseSampler`. Control where the search explores:
- **TPESampler** (Tree-structured Parzen Estimator) - default, state-of-the-art
- **RandomSampler** - baseline random search
- **GridSampler** - exhaustive grid search
- **CmaEsSampler** - CMA-ES algorithm
- **GPSampler** - Gaussian Process-based
- **NSGAIISampler** / **NSGAIIISampler** - multi-objective optimization
- **QMCSampler** - Quasi-Monte Carlo sampling
- **PartialFixedSampler** - fix some parameters, sample others
- Custom samplers implement `BaseSampler.sample(study, trial, distributions)`

#### Pruners (`optuna/pruners/`)
All inherit from `BasePruner`. Control when to stop unpromising trials:
- **HyperbandPruner** (aggressive successive halving)
- **SuccessiveHalvingPruner**
- **MedianPruner** (prune below median intermediate value)
- **PercentilePruner** (prune below percentile)
- **ThresholdPruner** (prune below threshold)
- **PatientPruner** (adaptive patience)
- **WilcoxonPruner** (statistical test-based)
- **NopPruner** (no pruning)
- Custom pruners implement `BasePruner.prune(trial, intermediate_value)`

#### Storage (`optuna/storages/`)
All inherit from `BaseStorage`. Control how results persist:
- **InMemoryStorage** - no persistence
- **RDBStorage** - SQLAlchemy-based (SQLite, MySQL, PostgreSQL, etc.)
- **JournalFileStorage** - file-based event log
- **JournalRedisStorage** - Redis-based event log
- **_CachedStorage** - wraps RDB with caching for performance
- **GrpcStorageProxy** - distributed/networked access for concurrent optimization
- Custom storages implement `BaseStorage` interface

### Trial API (`optuna/trial/`)

**Trial** (user-facing during optimization) and **FrozenTrial** (immutable snapshot):
- Users call `trial.suggest_*()` to propose hyperparameters during objective function execution
- `trial.suggest_categorical(name, choices)` - discrete choices
- `trial.suggest_int(name, low, high, log=False)` - integer range
- `trial.suggest_float(name, low, high, log=False)` - float range
- `trial.report(value)` - report intermediate values for pruning
- State progression: RUNNING → COMPLETE/PRUNED/FAIL

### Supporting Systems

**Distributions** (`optuna/distributions.py`):
- Define parameter spaces: `Categorical`, `IntDistribution`, `FloatDistribution`, `IntLogDistribution`, `FloatLogDistribution`

**Search Space** (`optuna/search_space/`):
- Dynamic search space construction during trial execution

**Importance Analysis** (`optuna/importance/`):
- Hyperparameter importance using Functional ANOVA (`_fanova/`) or tree-based methods

**Visualization** (`optuna/visualization/`):
- Plotly-based: contour plots, optimization history, Pareto front, parameter importances, parallel coordinates, etc.
- Matplotlib support available

**Multi-Objective** (`optuna/multi_objective/`):
- Pareto frontier management and multi-objective-specific utilities

**Terminator** (`optuna/terminator/`):
- Study-level termination conditions (beyond trial-level pruning)

**CLI** (`optuna/cli.py`):
- Command-line tools: `optuna studies` (list studies), `optuna history` (show trial history), etc.

---

## Data Flow: Complete Example

```python
import optuna

def objective(trial):
    # Sampler suggests hyperparameters
    x = trial.suggest_float("x", -10, 10)
    y = trial.suggest_int("y", 1, 100)

    # Execute objective function with suggested parameters
    score = x**2 + y

    # Pruner checks if trial should stop early
    # (if using a pruner that supports intermediate values)
    trial.report(score, step=0)

    return score

# Create study with pluggable components
study = optuna.create_study(
    sampler=optuna.samplers.TPESampler(),
    pruner=optuna.pruners.MedianPruner(),
    storage="sqlite:///db.sqlite3"  # Persists to SQLite
)

# Run optimization
study.optimize(objective, n_trials=100)

# Query results
print(study.best_trial.params, study.best_trial.value)
```

---

## Key Design Patterns

1. **Strategy Pattern**: All algorithms (samplers, pruners, storages) follow pluggable base class interface
2. **Define-by-Run API**: Users write imperative code, not declarative config—enables dynamic search spaces with conditionals
3. **Lazy Imports**: Optional dependencies loaded only when needed (via `optuna/_imports.py`)
4. **Immutable Snapshots**: `FrozenTrial` / `FrozenStudy` for thread-safe access to results
5. **Caching Layer**: RDB storage wrapped with `_CachedStorage` for performance
6. **Extensibility via Base Classes**: Clear interfaces for custom samplers, pruners, storages

---

## Important Files & Modules

| File/Module | Purpose |
|---|---|
| `optuna/study/study.py` | Core Study class (61KB, largest file) |
| `optuna/trial/_trial.py` | User-facing Trial API |
| `optuna/samplers/_tpe/` | TPE sampler implementation (default) |
| `optuna/storages/_rdb/` | SQLAlchemy-based storage backend |
| `optuna/visualization/` | Visualization functions |
| `optuna/importance/` | Hyperparameter importance analysis |
| `optuna/cli.py` | CLI tools (35KB) |
| `optuna/__init__.py` | Public API entry point |
| `optuna/distributions.py` | Parameter distribution types |

---

## Testing Philosophy

Optuna follows a [Test Policy](https://github.com/optuna/optuna/wiki/Test-Policy) ensuring quality:
- Tests mirror module structure (tests/study_tests/, tests/samplers_tests/, etc.)
- Comprehensive coverage of algorithms and backward compatibility
- Pre-commit hooks and CI validation enforce quality gates
- See [Coding Style Conventions](https://github.com/optuna/optuna/wiki/Coding-Style-Conventions) and [Deprecation Policy](https://github.com/optuna/optuna/wiki/Deprecation-policy) in the GitHub Wiki

---

## Before Opening a PR

1. **Format & lint**: Run `ruff check . --fix && ruff format .`
2. **Type check**: Run `mypy .` (strict mode)
3. **Run tests**: `pytest` for affected modules
4. **Test a single file**: `pytest tests/study_tests/test_study.py -k test_name`
5. **Update docs**: Add/update `.rst` or `.py` tutorials if adding features
6. **Keep PRs focused**: Related changes only (unrelated changes may cause PR rejection)

---

## Relevant Documentation

- **Contribution Guidelines**: See [CONTRIBUTING.md](./CONTRIBUTING.md)
- **Coding Style**: [Wiki - Coding Style Conventions](https://github.com/optuna/optuna/wiki/Coding-Style-Conventions)
- **Deprecation**: [Wiki - Deprecation Policy](https://github.com/optuna/optuna/wiki/Deprecation-policy)
- **Testing**: [Wiki - Test Policy](https://github.com/optuna/optuna/wiki/Test-Policy)
- **Learning Implementation**: [Minituna](https://github.com/CyberAgentAILab/minituna) - simplified version for learning
- **Integration Ecosystem**: [optuna-integration](https://github.com/optuna/optuna-integration) (50+ framework integrations)
