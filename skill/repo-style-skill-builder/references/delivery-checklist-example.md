# Delivery Checklist Example

这份示例展示这个 skill 一次完整执行结束时，应该交付什么。它的目标是防止流程停在“做了研究，但没有生成 style skill”。

## 场景

用户请求：

```text
研究这个仓库作者是怎么管理软件项目的，最后帮我生成一个可以复用这种风格的 skill。
```

## 标准交付清单

```markdown
## A. 全量数据确认

- [x] 已克隆 repo 到本地工作区
- [x] 已抓取 full issues
- [x] 已确认 issue 总数、编号范围、状态分布
- [x] 已导出 full commits
- [x] 已确认 commit 总数与时间分布
- [x] 已确认低编号 issue 未遗漏
- [x] 已物化 `artifacts/issues`
- [x] 已物化 `artifacts/commits`
- [x] 已物化 `artifacts/docs`

## B. 研究档案

- [x] full-data baseline
- [x] timeline and phase model
- [x] issue landscape summary
- [x] cross-phase evidence matrix
- [x] maintainer management profile
- [x] style abstraction notes

## C. 抽象质量检查

- [x] 已区分仓库事实与通用风格
- [x] 已删除项目专有命令、页面、协议、工具名
- [x] 已把具体实现翻译成治理类别
- [x] 已写明证据强项与证据边界

## D. 目标 style skill

- [x] 已创建新的 skill 目录
- [x] 已完成 SKILL.md
- [x] 已完成 agents/openai.yaml
- [x] 已补充 references
- [x] 已包含 evidence-index.md
- [x] 已包含 evidence-matrix.md
- [x] skill 主体使用通用语言
- [x] 已写清 style skill 的最小输入契约
- [x] 已给一段可复用的推荐输入模板
- [x] 源仓库专有证据只保留在 references
- [x] 若 maintainability 未升格为主轴，已在 references 写明原因
- [x] 已说明何时不该使用完整重治理流程

## E. 最终验证

- [x] style skill 已通过校验
- [x] 最终输出包含研究档案路径与 style skill 路径
- [x] 已保留 Validation Findings
- [x] 已保留 Builder Delta
- [x] 已保留 Regeneration Comparison
```

## 一个不完整交付的典型症状

如果出现以下任一情况，通常说明这个 skill 还没真正完成任务：

- 只有 maintainer 画像，没有 style skill
- 只有 style skill，没有全量研究档案
- style skill 主体仍然写满原项目专名
- 只分析了近期 issue，没有全量基线
- 没有区分“强证据”与“弱证据”

## 一个合格交付的判断标准

合格交付应该满足：

1. 别人可以从研究档案回溯你的判断依据。
2. 别人可以直接拿生成出的 style skill 去迁移到别的项目。
3. style skill 读起来像通用风格，不像原项目文档改写版。
