---
name: repo-style-skill-builder
description: "Analyze a repository end-to-end and generate a reusable style skill from the maintainer's project-management patterns. Use when the goal is not only to study issues, commits, code, tests, and docs, but to extract a generic, project-independent governance style and package it as a new skill. 用于从一个仓库出发，先做全量 issue、commit、代码、测试、文档分析，再提炼作者的项目治理风格，并最终生成一个与原项目内容脱钩的风格 skill。"
---

# Repo Style Skill Builder

把目标仓库的全量研究做成一份可复用的风格 skill。最终输出不是单纯分析报告，而是：

1. 全量证据研究档案
2. 一个新的风格 skill

## Quick Start

适合直接用这类请求触发：

- “研究这个 repo 的 issues 和 commits，总结作者怎么管理项目，并生成一个 style skill。”
- “不要只做报告，要把这个仓库作者的开发管理风格做成 skill。”
- “先抓全量 issue 和 commit，再从代码里找证据，最后生成一份去项目具体化的风格 skill。”
- “这是 GitHub 链接：`https://github.com/<owner>/<repo>`。你自己先把数据抓下来，再分析并生成 style skill。”

读取 `references/example-prompts.md` 看更完整的触发示例。

## Workflow

### 1. 输入契约与研究工作区

默认最小输入是一个 GitHub 仓库链接。

如果用户只提供 repo URL，先完成数据获取，再开始风格分析。不要要求用户预先准备 issues、commits、analysis 或 validation 文件。

在一个统一目录里管理：

```text
<workspace>/
  repo/
    <cloned-repo>/
  artifacts/issues/
  artifacts/commits/
  artifacts/docs/
  notes/analysis/
  skill/
```

把克隆仓库、原始导出、工作笔记和 skill 产物分开，保证可追溯。

### 2. 从 repo URL 物化本地工作区

当输入是 GitHub repo 链接时，默认执行：

1. 解析 owner/repo
2. 克隆仓库到 `repo/<cloned-repo>/`
3. 抓取 full issues，至少保留：
   - number
   - title
   - body
   - labels
   - state
   - created_at
   - closed_at
4. 导出 full commits，至少保留：
   - sha
   - message
   - author
   - date
   - 可回看 diff 的能力
5. 从本地仓库中提取相关代码、测试、文档
6. 把原始数据写入 `artifacts/`，再进入 `notes/analysis/` 和 `skill/`

优先获取方式：

- 代码与文档：`git clone`
- issues：优先 `gh` 或 GitHub API
- commits：`git log`、`git show`，必要时按样本回看 diff

工作区是执行过程中生成的产物，不是输入前提。

### 3. 先拿全量数据，再形成判断

在开始任何风格判断前，必须先确认：

1. issue 全量抓取完成
2. issue 号范围明确
3. commit 全量导出完成
4. 时间分布、标签分布、状态分布明确

如果 issue 号看起来偏大，不能假设“高编号就是全部”，必须验证低编号 issue 已在数据中。

### 4. 重建时间线与阶段

不要直接从最近 issue 抽结论。先用全量数据划阶段：

- 早期基础能力
- 中期产品收敛
- 平台化扩张
- 后期风险硬化与交付收口

阶段模型写清之后，才能开始跨阶段抽样。

### 5. 建立 issue -> commit -> code 证据链

对低、中、高编号都选样本。每个样本都回答：

1. issue 是否像实施合同
2. commit 是否按阶段推进
3. 代码、测试、文档是否兑现了 issue 承诺
4. 这条链支持哪类管理能力判断

优先保留文件级 anchors。尤其是测试锚点，尽量写成具体测试文件路径，而不是“相关测试”这类泛化描述。

用 `references/evidence-matrix-template.md` 组织样本。

### 6. 提取 maintainer 风格，而不是停在仓库描述

从证据里提取：

- 稳定动作
- 稳定偏好
- 稳定节奏
- 稳定 guardrails

例如：

- issue 合同化
- 先模型/契约，再功能，再硬化
- 阶段化推进并复评
- 持续做减法
- 风险治理与交付治理进入主线

不要只抽最显眼的工程特征。生成 style skill 前，至少显式检查这些维度是否成立：

- issue 合同化
- 模型或契约优先
- 阶段化推进
- maintainability 持续入账
- 风险与失败语义治理
- 交付与发布治理
- 文档与测试作为治理工具
- 产品语言与信息架构治理

### 7. 去项目具体化

这是最关键的一步。

把目标仓库里的专名替换成通用类别：

- 页面名 -> 管理面 / 配置面 / 用户入口
- 命令名 -> 入口定义 / 命令面
- 协议名 -> 协议基线 / 共享定义
- sidecar / shim / preview 等实现名 -> 入口绑定模型 / 统一兜底访问路径 / fallback 机制

不要把原仓库的命令、目录、协议名、工具名直接塞进最终 style skill。

用 `references/abstraction-rules.md` 做这一步。

### 8. 生成目标风格 skill

最终 style skill 应该包含：

- 风格主轴
- 典型推进节奏
- 常见反模式
- 迁移规则
- 推荐输入模板
- 必要的来源证据参考

目标 skill 的主体保持通用语言，源仓库专名只放在 references。

生成出来的 style skill 不能只说明“这是什么风格”，还要说明“用户应该怎么喂任务”。至少给一段可复用的推荐输入模板，让调用者知道最小输入应该包含：

- 工作项
- 当前项目上下文
- 范围或非目标
- 已知风险或约束
- 期望产出

用 `references/style-skill-template.md` 来生成目标 skill。

生成时要主动检查：

1. 哪些主轴只是局部现象，不该进主体
2. 哪些主轴在全量证据里很稳定，但容易因为“太不显眼”被漏掉
3. 文档/测试治理、产品语言治理、maintainability 是否应该成为独立主轴
4. 如果 `maintainability` 最终不升格为独立主轴，必须在 references 里写明不升格理由，避免读者无法判断这是有意取舍还是生成遗漏

目标 style skill 的最小文件集也要一次性生成完整：

```text
<generated-style-skill>/
  SKILL.md
  agents/openai.yaml
  references/
    style-pillars.md
    operating-rhythm.md
    adaptation-rules.md
    evidence-index.md
    evidence-matrix.md
```

其中：

- `evidence-index.md` 给高层风格索引
- `evidence-matrix.md` 保留可回溯的 issue -> commit -> code/doc/test 链
- `evidence-index.md` 如果覆盖范围比 `evidence-matrix.md` 更广，必须明确区分 `matrix-backed anchors` 和 `supporting anchors`，不要暗示每个索引项都有完整证据链
- 如果这套风格存在明显的重治理门槛，额外补一个 `When Not To Use` 或 `Lightweight Mode` 小节，避免误用

### 9. 产出最终包

默认最终包包括：

1. 全量基线
2. 时间线与阶段模型
3. 证据矩阵
4. maintainer 管理画像
5. 风格抽象说明
6. 新生成的 style skill
7. 闭环验证记录

### 10. 做闭环验证

当 style skill 生成出来后，不要默认它已经足够好。至少再做一轮闭环检查：

1. 用当前 builder 的规则重新审视生成结果
2. 记录缺口、漂移和遗漏项
3. 如果问题来自 builder 规则不够强，而不是 style skill 单独失手：
   - 先修改 builder
   - 再重生成 style skill
4. 只有当缺口能通过“修 builder 再重生成”自然收敛，才算 builder 真正增强了

闭环记录至少保留：

- Validation Findings
- Builder Delta
- Regeneration Comparison

这一步的重点不是手工润色某一个 style skill，而是提升 builder 的生成能力。

## 结果检查

如果流程正确，最后应该同时拿到两类东西：

1. 研究档案
- 全量基线
- 时间线
- 证据矩阵
- maintainer 画像

2. style skill
- 主体是通用风格
- references 里保留源仓库证据
- references 里包含 evidence index 和 evidence matrix
- 主体不带原项目专有名词

如果最后只有研究报告，没有新 skill，说明任务还没完成。

读取 `references/delivery-checklist-example.md` 看一个完整交付清单应该长什么样。

读取 `references/failure-case-example.md` 看一次不合格 repo 风格提炼通常是怎么失败的。

读取 `references/validation-loop.md` 看 builder 应该如何通过“修 builder -> 重生成”形成闭环。

## Guardrails

- 不要基于少量近期 issue 直接生成 style skill。
- 不要把项目专有名词直接写进目标 skill 主体。
- 不要把“这个作者代码写得快”误判成完整的项目管理能力。
- 不要跳过低编号 issue。
- 不要只读 issue 标题，不读 body。
- 不要只做研究，不产出最终 style skill。
- 不要在发现 style skill 缺口后只手工修 style skill，而不先判断 builder 规则是否需要增强。

## References

- 读 `references/ability-dimensions.md` 判断管理能力维度。
- 读 `references/evidence-matrix-template.md` 构建证据矩阵。
- 读 `references/abstraction-rules.md` 做去项目具体化。
- 读 `references/style-skill-template.md` 生成目标风格 skill。
- 读 `references/output-template.md` 打包最终研究结果。
- 读 `references/example-prompts.md` 看典型触发方式和预期产物。
- 读 `references/delivery-checklist-example.md` 看标准交付清单示例。
- 读 `references/failure-case-example.md` 看不合格提炼的典型失败模式。
- 读 `references/validation-loop.md` 看闭环验证与增强规则。
