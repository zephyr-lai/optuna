# Optuna 配置文件与工作流程详解

## 一、概述

本文档详细说明 Optuna 项目中各个配置文件的用途、它们之间的协作关系，以及从代码开发到 CI/CD 的完整工作流程。

---

## 二、配置文件清单

### 2.1 根目录配置文件

| 配置文件 | 作用 | 核心内容 |
|---------|------|---------|
| **pyproject.toml** | 项目配置主入口 | 依赖管理、工具配置 (ruff/mypy/pytest) |
| **.pre-commit-config.yaml** | Git 钩子配置 | 提交前自动运行的检查工具 |
| **.readthedocs.yml** | Read the Docs 配置 | 文档构建环境与流程 |
| **.dockerignore** | Docker 构建忽略 | Docker 构建时排除的文件 |
| **Dockerfile** | Docker 镜像构建 | Docker 镜像构建配置 |
| **CONTRIBUTING.md** | 开发者指南 | 人工可读的流程说明 |

### 2.2 GitHub 配置

| 配置文件路径 | 作用 | 核心内容 |
|-------------|------|---------|
| **.github/workflows/checks.yml** | 代码检查 | ruff/mypy 类型与格式检查 |
| **.github/workflows/tests.yml** | 测试套件 | 多 Python 版本测试 |
| **.github/workflows/sphinx-build.yml** | 文档构建 | Sphinx 文档与 doctest |
| **.github/workflows/dockerimage.yml** | Docker 构建 | Docker 镜像构建与发布 |
| **.github/workflows/pypi-publish.yml** | PyPI 发布 | 包发布到 PyPI/TestPyPI |
| **.github/workflows/mac-tests.yml** | macOS 测试 | macOS 平台测试 |
| **.github/workflows/windows-tests.yml** | Windows 测试 | Windows 平台测试 |
| **.github/workflows/tests-storage.yml** | 存储测试 | 数据库存储测试 |
| **.github/workflows/tests-with-minimum-versions.yml** | 最低版本测试 | 依赖版本兼容性测试 |
| **.github/workflows/checks-optional.yml** | 可选检查 | 可选功能代码检查 |
| **.github/workflows/matplotlib-tests.yml** | Matplotlib 测试 | 可视化相关测试 |
| **.github/workflows/reviewdog.yml** | 代码审查 | 自动代码审查 |
| **.github/workflows/stale.yml** | 议题管理 | 自动关闭 stale issues/PRs |
| **.github/PULL_REQUEST_TEMPLATE.md** | PR 模板 | Pull Request 模板 |
| **.github/FUNDING.yml** | 资助配置 | 资助信息配置 |
| **.github/ISSUE_TEMPLATE/** | Issue 模板 | Bug report、Feature request 等模板 |

---

## 三、开发工作流程

```
开发者
│
├─ 编辑代码
│
├─ ruff check --fix ────────▶ 自动修复格式问题
│
├─ ruff format ─────────────▶ 统一代码格式
│
├─ mypy . ─────────────────▶ 类型检查报告
│
├─ git add
│
└─ git commit ──────────────▶ pre-commit 钩子
                                 │
                                 ├─ ruff-check --fix
                                 │    (应用 pyproject.toml ruff 配置)
                                 │
                                 ├─ ruff-format
                                 │    (应用 pyproject.toml 配置)
                                 │
                                 └─ mypy
                                      (应用 pre-commit 中的参数配置)
                                           │
                                           ├─ 失败 ──▶ 阻止 commit
                                           │
                                           └─ 成功 ──▶ git push
                                                      │
                                                      ▼
                                            GitHub Actions CI
                                                 │
                                                 ├─ checks.yml (ruff/mypy)
                                                 ├─ tests.yml (多版本测试)
                                                 └─ ...
                                                      │
                                                      ├─ 失败 ──▶ PR 不能合并
                                                      │
                                                      └─ 成功 ──▶ PR 可以合并
```

---

## 四、GitHub Actions CI/CD 流程

### 4.1 完整 CI/CD 流程图

```
代码推送 ───────────────────────────────────────────────────────────────▶
  │
  │  GitHub Actions 触发以下工作流：
  │
  ├─────────────────────────────────────────────────────────────────┤
  │  checks.yml                                                    │
  │  ├─ ruff check .                                              │
  │  ├─ ruff format . --check --diff                              │
  │  └─ mypy .                                                    │
  │       │                                                       │
  │       └─ 失败 ──▶ PR 不能合并                                  │
  └─────────────────────────────────────────────────────────────────┘
                                    │
                                    ▼
  ┌─────────────────────────────────────────────────────────────────┐
  │  tests.yml (Python 3.9-3.14)                                  │
  │  ├─ pip install -e .[test,optional]                           │
  │  └─ pytest tests -n 8                                         │
  │       │                                                       │
  │       └─ 失败 ──▶ PR 不能合并                                  │
  └─────────────────────────────────────────────────────────────────┘
                                    │
                                    ▼
  ┌─────────────────────────────────────────────────────────────────┐
  │  sphinx-build.yml                                             │
  │  ├─ docs/source/conf.py 构建配置                              │
  │  ├─ make html (HTML 文档)                                      │
  │  └─ doctest (代码示例测试)                                     │
  │       │                                                       │
  │       └─ 失败 ──▶ PR 不能合并                                  │
  └─────────────────────────────────────────────────────────────────┘
                                    │
                                    ▼
  PR 合并到 master ───────────────────────────────────────────────▶
                                    │
                                    ▼
  ┌─────────────────────────────────────────────────────────────────┐
  │  .readthedocs.yml                                              │
  │  ├─ 触发 Read the Docs 构建                                    │
  │  ├─ Python 3.12 + Sphinx 构建                                  │
  │  └─ 发布到 optuna.readthedocs.io                               │
  └─────────────────────────────────────────────────────────────────┘
                                    │
                                    ▼
  ┌─────────────────────────────────────────────────────────────────┐
  │  dockerimage.yml                                               │
  │  ├─ 构建 Docker 镜像 (Python 3.9-3.12)                         │
  │  ├─ 测试镜像                                                   │
  │  └─ 推送到 Docker Hub                                          │
  └─────────────────────────────────────────────────────────────────┘
                                    │
                                    ▼
  ┌─────────────────────────────────────────────────────────────────┐
  │  pypi-publish.yml (发布版本时触发)                             │
  │  ├─ 构建源码包和 wheel 包                                       │
  │  ├─ 发布到 TestPyPI (定时任务)                                 │
  │  └─ 发布到 PyPI (release 时触发)                               │
  └─────────────────────────────────────────────────────────────────┘
```

### 4.2 各工作流触发条件

| 工作流 | push | PR | schedule | release | workflow_dispatch |
|--------|------|-----|----------|---------|-------------------|
| checks.yml | master | ✅ | 每周日-四 | - | ✅ |
| tests.yml | master | ✅ | 每周日-四 | - | ✅ |
| sphinx-build.yml | master | ✅ | - | - | ✅ |
| dockerimage.yml | master | ✅ (仅相关文件) | - | ✅ | - |
| pypi-publish.yml | - | - | 每日 | ✅ | - |
| mac-tests.yml | master | ✅ | - | - | - |
| windows-tests.yml | master | ✅ | - | - | - |
| tests-storage.yml | master | ✅ | 每周日-四 | - | - |
| tests-with-minimum-versions.yml | - | - | ✅ | - | - |
| checks-optional.yml | master | ✅ | - | - | - |
| matplotlib-tests.yml | master | ✅ | - | - | - |

---

## 五、Docker 构建流程

```
.dockerignore + Dockerfile ──────────────────────────────▶ Docker 构建
         │                                                 │
         │                                                 ▼
         │                              ┌────────────────────────────┐
         │                              │  Docker 构建步骤           │
         │                              │  1. python:${PYTHON_VERSION}│
         │                              │  2. 安装系统依赖           │
         │                              │     (openmpi, openblas)   │
         │                              │  3. 复制项目文件           │
         │                              │  4. 安装 Python 依赖       │
         │                              │     - . (基本依赖)         │
         │                              │     - .[checking,document] │
         │                              │     - .[optional,test]    │
         │                              │  5. 安装 Jupyter           │
         │                              │  6. 安装 RDB 绑定         │
         │                              │     (PyMySQL, psycopg2)   │
         │                              └────────────────────────────┘
         │                                                 │
         │                                                 ▼
         │                              ┌────────────────────────────┐
         │                              │  镜像标签                   │
         │                              │  - optuna/optuna:py3.9    │
         │                              │  - optuna/optuna:py3.10   │
         │                              │  - optuna/optuna:py3.11   │
         │                              │  - optuna/optuna:py3.12   │
         │                              │  - optuna/optuna:py3.9-dev │
         │                              │  - ...                    │
         │                              └────────────────────────────┘
         │                                                 │
         │                                                 ▼
         │                              ┌────────────────────────────┐
         │                              │  Docker Hub                │
         │                              │  docker push               │
         │                              └────────────────────────────┘
         │
         ▼
.dockerignore 内容：
  - 忽略所有文件
  - 仅保留 pyproject.toml, README.md, optuna/
```

---

## 六、文档构建流程

```
PR 合并 ──────────────────────────────▶ Read the Docs Webhook 触发
                                             │
                                             ▼
                              ┌────────────────────────────┐
                              │   Read the Docs 构建环境    │
                              │   - OS: ubuntu-22.04      │
                              │   - Python: 3.12          │
                              │   - APT: optipng, graphviz │
                              └────────────┬─────────────┘
                                           │
                                           ▼
                              ┌────────────────────────────┐
                              │  安装 Python 依赖           │
                              │  pip install -e .          │
                              │  pip install -e ".[document]"│
                              └────────────┬─────────────┘
                                           │
                                           ▼
                              ┌────────────────────────────┐
                              │  Sphinx 文档构建           │
                              │  docs/source/conf.py       │
                              └────────────┬─────────────┘
                                           │
                                           ▼
                              ┌────────────────────────────┐
                              │  输出格式                  │
                              │  - HTML (在线文档)        │
                              │  - PDF                    │
                              │  - ePub                   │
                              └────────────┬─────────────┘
                                           │
                                           ▼
                              ┌────────────────────────────┐
                              │   发布到 docs.optuna.org   │
                              └────────────────────────────┘
```

**Sphinx 文档构建：**
```
.github/workflows/sphinx-build.yml
  │
  ├─ documentation 任务
  │   ├─ make html (HTML 文档)
  │   └─ 上传 build/html 到 artifacts
  │
  └─ doctest 任务
      ├─ 运行文档中的代码示例测试
      └─ 确保代码示例可运行
```

---

## 七、PyPI 发布流程

```
版本发布 (release) ──────────────────────────────────────────────▶
                                     │
                                     ▼
                    ┌────────────────────────────────┐
                    │  pypi-publish.yml             │
                    │  - Python 3.12                │
                    │  - 构建 sdist + wheel         │
                    └────────────────┬───────────────┘
                                     │
                    ┌────────────────┴───────────────┐
                    │                              │
                    ▼                              ▼
           ┌────────────────┐            ┌────────────────┐
           │ TestPyPI       │            │ PyPI           │
           │ (每日定时任务)  │            │ (release 时)   │
           └────────────────┘            └────────────────┘
                    │                              │
                    │                              ▼
                    │                   ┌────────────────┐
                    │                   │ 用户可安装     │
                    │                   │ pip install optuna │
                    │                   └────────────────┘
                    │
                    ▼
           ┌────────────────┐
           │ 开发版版本号   │
           │ ${VERSION}${DATE}│
           └────────────────┘
```

---

## 八、配置文件协作关系

```
                           pyproject.toml
                           (单一配置源)
                                 │
            ┌────────────────────┼────────────────────┐
            │                    │                    │
            ▼                    ▼                    ▼
      ┌───────────┐      ┌───────────┐      ┌───────────┐
      │   ruff    │      │   mypy    │      │  pytest   │
      │ 直接读取   │      │ 需要同步   │      │ 直接读取   │
      └─────┬─────┘      └─────┬─────┘      └─────┬─────┘
            │                  │                    │
            └────────┬─────────┘                    │
                     │ (需要同步)                   │
                     ▼                              ▼
            .pre-commit-config.yaml
                 │
                 ├─ ruff-check --args [ --fix ]
                 ├─ ruff-format
                 └─ mypy --args [...] ← 手动同步

.readthedocs.yml ─────────────────────────▶ Read the Docs 构建环境
  │
  ├─ build.os: ubuntu-22.04
  ├─ build.tools.python: "3.12"
  ├─ sphinx.configuration: docs/source/conf.py
  └─ python.install: .[document]

Dockerfile + .dockerignore ──────────────▶ Docker 构建环境
  │
  ├─ ARG PYTHON_VERSION=3.9
  ├─ 安装系统依赖 (openmpi, openblas)
  └─ 安装 Python 依赖 (. + .[checking,document,optional,test])

.github/workflows/*.yml ───────────────▶ GitHub Actions CI/CD
  │
  ├─ checks.yml → ruff/mypy 检查
  ├─ tests.yml → pytest 测试
  ├─ sphinx-build.yml → 文档构建
  ├─ dockerimage.yml → Docker 镜像
  └─ pypi-publish.yml → PyPI 发布
```

---

## 九、三道质量关口

```
第一道：本地开发
  $ ruff check . --fix && ruff format . && mypy .
            │
            ▼
第二道：Git 提交 (pre-commit)
  ruff-check → ruff-format → mypy → 任一失败都阻止 commit
            │
            ▼
第三道：CI/CD (GitHub Actions)
  checks.yml → tests.yml → sphinx-build.yml → ...
```

**文档质量关口：**
```
PR 合并 ──▶ Read the Docs 自动构建 ──▶ 发布到 optuna.readthedocs.io
```

**Docker 质量关口：**
```
Dockerfile 变更 ──▶ dockerimage.yml ──▶ 构建镜像 ──▶ 测试镜像 ──▶ 推送到 Docker Hub
```

---

## 十、关键配置详解

### 10.1 pyproject.toml - ruff 配置

```toml
[tool.ruff]
line-length = 99              # 行长度限制
target-version = "py39"       # Python 3.9+

[tool.ruff.lint]
select = ["E", "W", "F", "I"]  # 启用规则
# E/W: pycodestyle 错误/警告
# F: pyflakes
# I: isort (导入排序)

[tool.ruff.lint.isort]
known-first-party = ["optuna", "tests", "docs"]  # 视为 first-party
lines-after-imports = 2          # import 分组后空行
force-single-line = true         # 每个导入单独一行
force-sort-within-sections = true  # 同一分组内排序
```

### 10.2 pyproject.toml - mypy 配置

```toml
[tool.mypy]
# 严格模式 (必须保持与 pre-commit 同步)
warn_unused_configs = true
disallow_untyped_calls = true     # 函数调用必须有类型
disallow_untyped_defs = true     # 函数定义必须有类型
disallow_incomplete_defs = true   # 不允许不完整的类型定义
check_untyped_defs = true        # 检查未标注的类型
no_implicit_optional = true      # 不允许隐式 Optional
warn_redundant_casts = true       # 警告冗余的类型转换
strict_equality = true            # 严格相等检查
extra_checks = true               # 额外检查
no_implicit_reexport = true      # 不允许隐式再导出
ignore_missing_imports = true    # 忽略导入的类型检查
exclude = [".venv", "venv", "build", "docs", "tutorial"]
```

### 10.3 pyproject.toml - pytest 配置

```toml
[tool.pytest.ini_options]
addopts = "--color=yes"  # 彩色输出
filterwarnings = 'ignore::optuna.exceptions.ExperimentalWarning'  # 过滤实验警告
markers = [
  "slow: marks tests as slow (deselect with '-m \"not slow\"')"
]
```

### 10.4 .pre-commit-config.yaml

```yaml
repos:
  # ruff - 直接读取 pyproject.toml
  - repo: https://github.com/astral-sh/ruff-pre-commit
    rev: v0.14.4
    hooks:
      - id: ruff-check
        args: [ --fix ]
      - id: ruff-format

  # mypy - 需要手动同步参数
  - repo: https://github.com/pre-commit/mirrors-mypy
    rev: v1.16.0
    hooks:
      - id: mypy
        additional_dependencies: [
          "alembic>=1.5.0",
          "numpy",
          "sqlalchemy>=1.3.0",
          # ... 其他依赖
        ]
        exclude: "docs|tutorial|optuna/storages/_rdb/alembic"
        args: [
          --warn-unused-configs,
          --disallow-untyped-calls,
          --disallow-untyped-defs,
          --disallow-incomplete-defs,
          --check-untyped-defs,
          --no-implicit-optional,
          --warn-redundant-casts,
          --strict-equality,
          --extra-checks,
          --no-implicit-reexport,
          --ignore-missing-imports,
        ]
```

### 10.5 .readthedocs.yml

```yaml
version: 2

build:
  os: ubuntu-22.04
  tools:
    python: "3.12"
  apt_packages:
    - optipng
    - graphviz

sphinx:
  configuration: docs/source/conf.py

formats: all

python:
  install:
    - method: pip
      path: .
      extra_requirements:
        - document
```

### 10.6 .dockerignore

```
# Ignore everything
**

!pyproject.toml
!README.md
!optuna

**/__pycache__
```

### 10.7 Dockerfile

```dockerfile
ARG PYTHON_VERSION=3.9

FROM python:${PYTHON_VERSION}

ENV PIP_OPTIONS "--no-cache-dir --progress-bar off"

RUN apt-get update \
    && apt-get -y install openmpi-bin libopenmpi-dev libopenblas-dev \
    && rm -rf /var/lib/apt/lists/* \
    && pip install --no-cache-dir -U pip \
    && pip install ${PIP_OPTIONS} -U setuptools

WORKDIR /workspaces
COPY . .

ARG BUILD_TYPE='dev'

RUN if [ "${BUILD_TYPE}" = "dev" ]; then \
        pip install ${PIP_OPTIONS} -e '.[checking, document, optional, test]' --extra-index-url https://download.pytorch.org/whl/cpu; \
    else \
        pip install ${PIP_OPTIONS} -e .; \
    fi \
    && pip install ${PIP_OPTIONS} jupyter notebook

# Install RDB bindings.
RUN pip install ${PIP_OPTIONS} PyMySQL cryptography psycopg2-binary

ENV PIP_OPTIONS ""
```

---

## 十一、配置同步表

| 工具 | pyproject.toml | .pre-commit-config.yaml | 同步需求 |
|-----|---------------|------------------------|---------|
| **ruff** | 直接读取 | 直接读取 | 无需同步 |
| **mypy (命令行)** | 直接读取 | - | 无需同步 |
| **mypy (pre-commit)** | - | args 中手动复制 | 必须手动同步 |
| **pytest** | 直接读取 | - | 无需同步 |
| **Read the Docs** | .[document] 依赖 | - | 无需同步 |
| **Docker** | .[checking,document,optional,test] | - | 无需同步 |

---

## 十二、快速参考

### 12.1 安装依赖

```bash
# 基础安装
pip install -e .

# 开发工具 (ruff, mypy)
pip install ".[checking]"

# 测试依赖
pip install ".[test,optional]"

# 文档构建依赖
pip install -e ".[document]"

# Docker 构建依赖
pip install -e ".[checking,document,optional,test]"

# pre-commit 钩子
pip install pre-commit
pre-commit install
```

### 12.2 本地代码检查

```bash
# ruff 检查 + 自动修复
ruff check . --fix

# ruff 格式化
ruff format .

# mypy 类型检查
mypy .

# 或者一次性运行
ruff check . --fix && ruff format . && mypy .
```

### 12.3 运行测试

```bash
# 运行所有测试
pytest

# 运行指定文件
pytest tests/path/to/test_file.py

# 运行指定测试函数
pytest tests/path/to/test_file.py -k test_func_name

# 跳过慢速测试
pytest -m "not slow"
```

### 12.4 本地构建文档

```bash
# 进入 docs 目录
cd docs

# 构建 HTML 文档
make html

# 查看生成的文档
# 打开 build/html/index.html
```

### 12.5 Docker 相关

```bash
# 构建 Docker 镜像
docker build --build-arg PYTHON_VERSION=3.12 --build-arg BUILD_TYPE=dev .

# 运行 Docker 镜像
docker run -it optuna/optuna:py3.12-dev

# 在容器中运行测试
docker run optuna/optuna:py3.12-dev pytest tests -m "not slow"
```

### 12.6 pre-commit 钩子

```bash
# 运行所有 pre-commit 钩子
pre-commit run --all-files

# 针对特定文件
pre-commit run --files <files>
```

---

## 十三、完整工作流程图

```
开发者 ──▶ 编辑代码 ──▶ ruff/mypy 检查 ──▶ git commit
                                                    │
                                                    ▼
                                          pre-commit 钩子检查
                                                    │
                                          成功 ──▶ git push
                                                    │
                                                    ▼
                                          GitHub Actions CI
                                                    │
                                          ├─ checks.yml (ruff/mypy)
                                          ├─ tests.yml (多版本测试)
                                          ├─ sphinx-build.yml (文档)
                                          └─ ...
                                                    │
                                          成功 ──▶ PR 合并
                                                    │
                                                    ▼
                                          Read the Docs 自动构建
                                                    │
                                          发布 ──▶ optuna.readthedocs.io
                                                    │
                                                    ▼
                                          Docker 镜像构建
                                                    │
                                          发布 ──▶ Docker Hub
                                                    │
                                                    ▼
                                          (版本发布时) ──▶ PyPI 发布
```

---

## 十四、常见问题

### Q1: 为什么 mypy 在 pre-commit 和命令行中配置不同？

因为 mypy 官方 pre-commit 镜像不支持直接从 pyproject.toml 读取 mypy 配置段，所以需要在 `.pre-commit-config.yaml` 的 `args` 中手动复制这些参数。

### Q2: ruff 为什么不需要同步配置？

ruff 从 v0.1.0 开始原生支持 pyproject.toml 配置，ruff-check 和 ruff-format 钩子会自动读取 pyproject.toml 中的 ruff 配置。

### Q3: Read the Docs 什么时候触发构建？

Read the Docs 通过 Webhook 监听 GitHub 仓库，当 PR 合并到默认分支（通常是 main/master）时自动触发文档构建。

### Q4: Docker 镜像有哪些版本？

- Python 3.9, 3.10, 3.11, 3.12
- 每个版本有基础版和 dev 版 (安装所有依赖)

### Q5: 如果 CI 和本地检查结果不一致怎么办？

确保：
1. mypy 参数在 pyproject.toml 和 .pre-commit-config.yaml 中保持一致
2. CI 和本地使用相同版本的 ruff 和 mypy
3. 依赖版本一致

---

## 十五、相关资源

- [Optuna CONTRIBUTING.md](../CONTRIBUTING.md)
- [Optuna Wiki - Coding Style Conventions](https://github.com/optuna/optuna/wiki/Coding-Style-Conventions)
- [Ruff 官方文档](https://docs.astral.sh/ruff/)
- [Mypy 官方文档](https://mypy.readthedocs.io/)
- [Pre-commit 官方文档](https://pre-commit.com/)
- [Read the Docs 官方文档](https://docs.readthedocs.io/)
- [GitHub Actions 官方文档](https://docs.github.com/en/actions)
- [Docker 官方文档](https://docs.docker.com/)
