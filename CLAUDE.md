# workbench-studio-harness

Python 3.11+ 包（`src/workbench_harness`），CLI 入口 `wh`，另有静态站点 JS 画布（`site/`）。

## 验收命令（完成判据）

每次改动后按顺序运行，全部通过才算完成：

```sh
uv sync --group dev
uv run ruff format --check .
uv run ruff check .
uv run pytest
node --test tests/*.test.mjs
```

若改动了案例 JSON 模型，还要同步 `docs/case.schema.json`（`uv run wh schema`）并运行 `uv run python scripts/check_a2ui.py --fetch`。

驱动真实应用做行为级取证时使用项目技能 `/verify-workbench`（位于 `.claude/skills/verify-workbench/`）。

## 工作约定

- 使用 `uv run` 运行 Python/pytest，不要直接调用系统 `pytest`。
- 所有手动 CLI 验证都加 `--db <临时目录>/state.db`，不要污染默认数据库或工作区文件。
- 改动遵循最小可验证单元：一个小步验证通过后再做下一个；无进展的改动回退，不堆叠无效防御代码。
- 代码风格：ruff line-length 100；不写多余注释，约束尽量用类型或校验表达。
- 提交信息使用英文 Conventional Commits（如 `feat: ...`、`fix: ...`）。
- 无人值守/通宵运行时：在独立 worktree 的分支上工作，直接提交（commit）不必询问；默认不 push、不合 main，除非任务明确授权；每轮用 `show-me-your-work` 记录决策到 `.audit/<task>.tsv`（本地审计，不入库）。
- PR 交付走 `gh pr create` 并确认 GitHub Actions `ci` 检查通过。
