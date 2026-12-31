# Matt Pocock's Skills（工程师向 AI 代理技能集）

- **来源**：<https://github.com/mattpocock/skills>
- **作者**：Matt Pocock，知名 TypeScript 教育者（Total TypeScript 作者）
- **链接验证**：2026-12-31 实测抓取成功——仓库主页及完整 README（webReader）、完整文件树（GitHub git trees API，默认分支 main）、`skills/productivity/grilling/SKILL.md` 原文（raw.githubusercontent.com）。README 显示最近推送 2026-12-28，仍在活跃更新。

## 它是什么

Matt Pocock 日常使用的个人 AI 编码代理技能集，口号 "Skills for Real Engineers"——面向真实工程，不是 vibe coding。定位与 GSD、BMAD、Spec-Kit 这类全流程接管型方法相反：每个技能都小、易改、可组合、不绑定模型，作者明确鼓励 fork 后改成自己的版本。

README 给出的四个设计动机，也是这套技能的使用心法：

1. **对齐**：代理没做你想要的 → 动手前先用拷问式访谈（grill）对齐需求
2. **共享语言**：维护 `GLOSSARY.md` 领域词汇表，代理用项目术语说话，命名一致、省 token
3. **反馈回路**：`/tdd` 红绿重构循环、`/diagnosing-bugs` 纪律化调试，让代理看得见代码是否真的能跑
4. **每天投资设计**：`/improve-codebase-architecture` 定期扫描"加深模块"的重构机会，对抗代理加速带来的软件熵增

## 实际结构（以仓库为准）

文件按 `skills/<分类>/<技能名>/SKILL.md` 组织。公开发布的技能分两大类，类内再按"谁能调用"分两档：**用户调用**（只能由你输入 `/命令` 触发，负责编排流程）和**模型调用**（你或代理在任务匹配时自动使用，承载可复用纪律）。

> 注意：一些介绍（包括最初提需求时的描述）把它按 "Build / Diagnose / Shape the Codebase / Review and Ship / Manage the Session" 等主题分组，并把 `loop-me` 列为正式技能。实测仓库已不按主题分组，`loop-me` 目前只在 `skills/in-progress/` 里未发布。以下为 2026-12-31 实测结构。

### skills/engineering/（20 个，日常代码工作）

用户调用：

- `ask-matt`：问当前情况该用哪个技能/流程，相当于本仓库用户级技能的路由器
- `grill-with-docs`：拷问式访谈，同时构建项目领域模型，就地更新 `GLOSSARY.md` 和 ADR
- `triage`：用一组 triage 角色状态机推进 issue 分诊
- `improve-codebase-architecture`：扫描代码库找"加深模块"机会，出可视化 HTML 报告，选中一个后 grill 推进
- `setup-matt-pocock-skills`：每仓库跑一次的初始化（issue tracker、triage 标签、文档位置），用其他工程技能前先跑它
- `to-spec`：把当前对话直接综合成 spec 发到 issue tracker，不再访谈
- `to-tickets`：把计划/spec/对话拆成一组示踪弹（tracer-bullet）工单，声明彼此的阻塞关系
- `implement`：按 spec 或工单实施，在约定接缝处驱动 `/tdd`，收尾 `/code-review` 后提交
- `implement-spec`：在一条集成分支上实现整个 spec，按任务图在就绪前沿并发跑 implementer 子代理
- `wayfinder`：把超出单会话容量的大块工作规划成 issue tracker 上的决策工单地图，逐个解决直到路线清晰
- `retro`：会话结束后按严重度建议改进代理环境（导航、自动检查、编码规范、steering 文件、工具）

模型调用：

- `prototype`：造一次性原型回答设计问题——单文件 HTML 验证状态/逻辑，或多套差异巨大的 UI 从同一路由切换
- `diagnosing-bugs`：硬 bug 与性能回归的纪律化诊断环：让反馈回路对该 bug 变红 → 最小化 → 假设 → 插桩 → 修复 → 回归测试
- `research`：对高信任一手来源做调研，产出带引用的 Markdown 存进仓库，作为后台代理运行
- `tdd`：红绿重构循环的测试驱动开发，一次一个垂直切片地实现功能或修 bug
- `domain-modeling`：主动打磨领域模型——对照词汇表挑战术语、边界场景压测、就地更新 `GLOSSARY.md` 和 ADR
- `codebase-design`：设计"深模块"的共享纪律与词汇：小接口后藏大量行为、放在干净接缝、经接口可测
- `code-review`：对 diff 做双轴评审——Standards（仓库编码规范 + Fowler 坏味道基线）与 Spec（是否忠实实现原始 issue/spec），并行子代理互不污染
- `pr`：PR 描述应有的形状：最小可视化摘要、前后证据、合并风险判断（单向/双向门 + 影响半径）
- `wizard`：生成交互式 bash 向导，带人走完只有人能做的步骤（开基础设施、配密钥、陌生第三方控制台、一次性迁移）

### skills/productivity/（7 个，通用工作流，不限于代码）

用户调用：

- `grill-me`：被无情访谈你的计划或设计，直到设计树每个分支都有结论
- `handoff`：把当前对话压缩成交接文档，让另一个代理接手继续
- `teach`：跨多次会话教你一项新技能/概念，用当前目录做有状态的教学工作区
- `to-questionnaire`：把你一个人定不了的决策变成 Markdown 问卷，发给能定的人异步填或会上一起过
- `wait-what`：消息没看懂的瞬间触发——代理用你缺的上下文、按词汇表术语重新讲一遍

模型调用：

- `grilling`：无情访谈用户直到设计树全部解决；`grill-me`、`grill-with-docs`、`triage`、`wayfinder`、`improve-codebase-architecture` 背后的可复用访谈原语（按轮次推进"前沿"问题：事实自己查子代理，决策留给用户）
- `writing-for-agents`：为代理写文档的方法——skills、AGENTS.md/CLAUDE.md 及一切被指针引用的文档

### 未发布目录

- `skills/in-progress/`（9 个，开发中）：`claude-handoff`、`ea`、`loop-me`、`perfect-docs`、`setup-ts-deep-modules`、`software-factory`、`writing-beats`、`writing-fragments`、`writing-shape`
- `skills/misc/`（3 个，杂项）：`git-guardrails-claude-code`、`migrate-to-shoehorn`、`scaffold-exercises`
- `skills/deprecated/`：仅剩 README，无技能

## 安装与使用

**Claude Code**（官方插件市场，自更新）：

```bash
claude plugin install mattpocock-skills@claude-plugins-official
```

**其他代理**（README 提供）：Codex 用 `codex plugin marketplace add mattpocock/skills` + `codex plugin add mattpocock-skills@mattpocock`；GitHub Copilot（CLI 与 VS Code）与 Gemini CLI 各有对应命令；通用方法（cursor、opencode、devin、windsurf、amp、pi 等）：

```bash
npx skills@latest add mattpocock/skills -a <agent>
```

安装后**每个仓库跑一次 `/setup-matt-pocock-skills`**：选 issue tracker（GitHub / GitLab / 本地文件）、triage 用的标签、文档存放位置。

注意两点：

1. 插件版（自动更新）和 skills.sh 复制版（文件进项目、手动改）二选一，都装会得到两份技能
2. 要锁版本时可以用完整 commit SHA 安装单个技能，`skills-lock.json` 会记录来源

**上手路径**（README 推荐）：每次改动前先 `/grill-me`（非代码）或 `/grill-with-docs`（代码，作者称领域模型是全仓库最强的技术）；写代码配 `/tdd`；每隔几天跑一次 `/improve-codebase-architecture`。想快速定位用 `ask-matt`。
