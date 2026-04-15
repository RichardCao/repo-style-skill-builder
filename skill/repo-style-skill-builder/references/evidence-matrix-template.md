# Evidence Matrix Template

每个样本都按这个结构写：

```markdown
### `#<number>` <title>

- `issue contract`
  - 背景、目标、范围、非目标、完成标准是否明确

- `commit arc`
  - 哪些 commits 对应这条 issue
  - 是否存在明显阶段顺序

- `code/doc/test anchors`
  - 哪些文件、符号、测试、文档真正兑现了 issue
  - 测试锚点优先写具体测试文件路径；如果确实依赖多处测试，列 2 到 3 个最关键的文件，不要只写“相关测试”

- `management signal`
  - 这条链支持哪类管理能力判断

- `evidence strength`
  - strong / medium / weak
  - 歧义在哪里；如果无明显歧义，也要显式写“无明显歧义，原因是……”
```

## 抽样要求

至少覆盖：

- 低编号 issue
- 中段收敛 issue
- 高编号硬化 issue
- 至少一条 maintainability issue
- 至少一条交付治理 issue
- 至少一条风险治理 issue

目标 style skill 的 `references/evidence-matrix.md` 可以从这里裁剪，但不能降级成只有 issue 编号和一句判断的证据索引。

目标 style skill 的 `references/evidence-index.md` 如果引用了未进入 matrix 的样本，必须把它们标成 `supporting anchors` 或等价类别，不能让读者误以为这些样本也已有完整证据链。
