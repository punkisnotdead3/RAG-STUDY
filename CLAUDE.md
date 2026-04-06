# CLAUDE.md

## Python 包管理

### 规则

- 使用 **uv** 作为默认的 Python 包管理工具。
- 使用 **uv venv** 创建项目虚拟环境，默认虚拟环境目录为 `.venv`。
- 运行 Python 脚本、模块或命令时，优先使用 **`uv run`**。
- 安装、同步、导出依赖时，优先使用 **uv**，不要直接使用 `pip install`，除非用户明确要求。
- 如果项目已经存在 `pyproject.toml`，优先基于它管理依赖；如果项目仍使用 `requirements.txt`，则继续兼容该方式。

### 推荐做法

```bash
# 创建虚拟环境
uv venv

# 运行 Python 脚本
uv run python script.py

# 运行模块
uv run python -m package.module

# 安装依赖
uv pip install pandas numpy

# 根据 requirements.txt 安装
uv pip install -r requirements.txt

# 导出依赖
uv pip freeze > requirements.txt
```

### 说明

- 优先保持依赖管理方式一致，不混用 `pip` 和 `uv`。
- 如果需要执行一次性 Python 命令，也优先使用 `uv run python`。
- 在没有特别说明时，默认按这个规则处理本仓库中的 Python 环境和依赖。

---

*更新于 2026-04-05*
