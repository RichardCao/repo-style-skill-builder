# 风格 Skill 模板

目标风格 skill 推荐结构：

```text
<style-skill-name>/
  SKILL.md
  agents/openai.yaml
  references/
    style-pillars.md
    operating-rhythm.md
    adaptation-rules.md
    evidence-index.md
    evidence-matrix.md
```

最小文件集不能只停在 `SKILL.md`。`references/` 至少要同时给高层风格索引和可回溯的 evidence matrix。

```markdown
---
name: <style-skill-name>
description: <这套风格抓住了什么，以及适合何时使用>
---

# <风格名>

一句话说明这套风格的核心。

## 快速触发

- ...
- ...

## 最小输入契约

- 工作项或需求
- 当前项目 / 代码上下文
- 范围
- 非目标
- 已知风险、约束或历史包袱
- 期望先输出什么

## 风格主轴

### 1. ...
### 2. ...
### 3. ...

## 实际执行方式

### 面对新工作时
### 写计划时
### 评审方案时

## 推荐输入模板

给一段以后可反复复制使用的 prompt，明确这个风格 skill 的最小输入。

推荐包含：

- 工作项或需求
- 当前项目/代码上下文
- 范围
- 非目标
- 已知风险、约束或历史包袱
- 期望先输出什么

示例：

```text
用 $<style-skill-name> 推进这项工作。

背景：
...

目标：
...

范围：
...

非目标：
...

当前代码位置 / 系统上下文：
...

已知风险 / 历史包袱 / 约束：
...

请先输出：
1. 实施合同
2. 分阶段计划
3. 风险与回归检查点
4. 如有必要，指出哪些旧路径应删除、收口或兼容
```

## 转译规则

- 如何保持通用
- 哪些专名不能带入

## 不适用场景与轻量模式

- 什么时候不该上完整重治理流程
- 什么情况下可以只保留轻量边界说明

## 约束

- 这套风格常见误用

## 参考材料

- 风格主轴说明
- 推进节奏
- 转译规则
- 证据索引与证据矩阵
```

## 必须满足

- 主体语言通用
- 如果目标使用场景主要是中文，默认优先用中文标题和中文正文；不要保留没有必要的英文句式
- 但像 `issue`、`commit`、`source of truth`、`shared model`、`maintainability`、`fallback` 这类稳定技术词，可以保留
- 不把原项目专名写进主轴
- 生成 skill 必须写清它的最小输入契约，不能只写风格主张
- 生成 skill 应给一段可复用的推荐输入模板，而不是只给零散触发句
- 证据 references 足够让人回溯风格来源
- references 不能只有 issue 编号和一句判断；必须至少有一个 `evidence-matrix.md` 保留 issue -> commit -> code/doc/test anchors
- 不要只写最显眼的工程主轴；必须检查是否还存在：
  - docs/tests 作为治理工具
  - 产品语言/信息架构治理
  - maintainability 持续入账
- 如果这些维度在全量证据里稳定成立，应该上升为主轴或明确子节，而不是只藏在来源说明里
- 如果 `maintainability` 最终不升格为独立主轴，必须在 references 里写明不升格理由
