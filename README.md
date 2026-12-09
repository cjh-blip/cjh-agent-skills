# cjh-agent-skills

日常在用的四个 agent skill。核心是一件事：**把「想清楚 → 做计划 → 做完收尾」这套流程固化成可执行的文件**，而不是每次靠记忆重来。

| skill | 干什么 | 什么时候触发 |
|---|---|---|
| [plan](./skills/plan/) | 只出计划，不动手。把「做还是不做 / 怎么做」写成可执行的 Markdown | 想要方案、任务拆解、开工前规划 |
| [standard-task-flow](./skills/standard-task-flow/) | 六步链：素材 → grill 拷问定案 → 决策 → 计划 → 按准则执行 → 洁癖收尾 | 一件事从模糊想法推进到干净交付 |
| [neat-freak](./skills/neat-freak/) | 洁癖收尾：让代码、运行态、文档、规则、记忆、工作区彼此一致 | 「整理一下」「docs 和代码对不上」「交接前同步」 |
| [prompt-forge](./skills/prompt-forge/) | 把模糊想法翻译成对方 Agent 能最大化产出的结构化指令（ICE 三要素） | 「帮我写个提示词」「不知道怎么跟它说」 |

四个是**串联**用的，不是四选一：想法模糊先 prompt-forge，要定案走 standard-task-flow 的 grill，要落地用 plan，做完用 neat-freak 收尾。

## 安装

把对应的 `skills/<name>/` 整个目录复制进你的 agent skills 目录：

| 平台 | 路径 |
|---|---|
| Antigravity | `~/.gemini/config/skills/` |
| Claude Code | `~/.claude/skills/` |
| HanaAgent | `~/.hana/skills/` |

每个 skill 的 `SKILL.md` 带 YAML frontmatter（`name` / `description`），描述里写了触发条件，装进去就能被自动唤起。

## 历史

四个 skill 原来各自一个仓，2026-12-09 合并到这里。**完整提交历史留在归档仓**：

- [plan](https://github.com/cjh-blip/plan) · [standard-task-flow](https://github.com/cjh-blip/standard-task-flow) · [neat-freak](https://github.com/cjh-blip/neat-freak) · [prompt-forge](https://github.com/cjh-blip/prompt-forge)

合并的理由很直接：四个各占一个仓库，在主页上会把「照明自动化」这条主线稀释掉；而它们本来就是一套流程的四个环节。

## License

MIT
