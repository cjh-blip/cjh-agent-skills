# plan

Plan Mode skill for AI agents (HanaAgent / Claude Code / compatible platforms).

## 功能

把「做还是不做 / 怎么做」变成一份可执行的 Markdown 计划文档，不做任何实现。

## 触发场景

用户想要一个计划而不是执行时：方案设计、任务拆解、开工前规划。

## 安装

把 `SKILL.md` 放到你的 Agent skill 目录（如 `~/.hanako/skills/plan/` 或 `.claude/skills/plan/`）。

## 行为约定

- 本回合只做规划，不实现代码、不执行变更、不做外部动作
- 产出物：`plans/` 下的 Markdown 计划（可见目录）
- 计划需具体可执行：含文件路径、命令、验证步骤

## 版本

v1.0.0
