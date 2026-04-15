# Example Prompts

这些示例用于帮助判断何时该触发这个 skill，以及它应该产出什么。

## 1. 直接生成 style skill

用户请求：

```text
研究这个 GitHub 仓库的 issues、commit 和代码，分析作者是怎么管理软件项目的，最后做成一个可复用的 style skill。
```

预期动作：

- 建研究工作区
- 抓全量 issues 和 commits
- 做阶段划分与证据矩阵
- 提炼 maintainer 风格
- 生成新的 style skill

## 2. 用户明确要求“不要只做报告”

用户请求：

```text
不要只给我分析报告，我希望最后得到一个 skill，能复用这位作者的项目管理风格。
```

预期动作：

- 把研究报告当中间产物
- 最终必须产出 style skill

## 3. 用户要求去项目具体化

用户请求：

```text
从这个项目里提炼方法，但 skill 必须与项目专有内容脱钩，不能直接写进原项目命令和协议名。
```

预期动作：

- 应用 `abstraction-rules.md`
- 把专名翻译成治理类别
- 只在 references 保留源仓库证据

## 4. 用户只给 GitHub 链接

用户请求：

```text
这是仓库链接：https://github.com/<owner>/<repo>
你自己先抓全量 issues、commits 和代码，再分析作者怎么管理项目，最后生成一个 style skill。
```

预期动作：

- 解析 owner/repo
- 克隆仓库到本地工作区
- 抓取 full issues 和 full commits
- 从本地代码中提取 docs / tests / relevant modules
- 先物化 `artifacts/`，再进入分析与 skill 生成

## 5. 典型最终产物

一个完整执行通常会产出：

```text
repo/
  <cloned-repo>/

artifacts/
  issues/
  commits/
  docs/

notes/analysis/
  full baseline
  timeline
  evidence matrix
  management profile
  validation findings
  builder delta
  regeneration comparison

skill/<generated-style-skill>/
  SKILL.md
  agents/openai.yaml
  references/style-pillars.md
  references/operating-rhythm.md
  references/adaptation-rules.md
  references/evidence-index.md
  references/evidence-matrix.md
```

其中：

- `evidence-index.md` 给高层证据地图
- `evidence-matrix.md` 保留可回溯的 issue -> commit -> code/doc/test anchors
- validation artifacts 用来记录这次生成是否还存在缺口，以及 builder 是否需要继续增强

## 6. 何时不该用这个 skill

以下情况不必触发：

- 只是想快速总结某个单独 issue
- 只是想看最近几条 commit
- 只是想做普通 code review

这些都还不到“从 repo 生成 style skill”的强度。
