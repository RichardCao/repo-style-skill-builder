# Ability Dimensions

用这些维度判断 maintainer 的项目治理能力。

## 1. Problem Framing And Boundary Control

强证据：

- issue 写清背景、目标、范围、非目标、完成标准
- commit 没有明显扩 scope
- 代码、文档、测试边界一致

## 2. Contract Or Model First Execution

强证据：

- 共享定义、协议基线、状态模型先于入口功能落地
- 多个入口从同一真相源派生

## 3. Staged Delivery Of Complex Changes

强证据：

- issue 或设计文档显式分阶段
- commit 序列与阶段同构
- 阶段间有复评记录

## 4. Maintainability As A First-Class Track

强证据：

- 早期就有模块拆分、大文件治理、行为不变式重构
- 测试没有因为拆分而被丢弃

## 5. Product Language And Information Architecture Governance

强证据：

- 明确清理内部术语
- 统一菜单、帮助、管理面或 onboarding 叙事
- 用户可见面围绕任务而不是实现细节组织

## 6. Risk And Failure-Mode Governance

强证据：

- stale、replay、backpressure、fallback、upgrade failure、auth boundary 都被显式治理
- 代码里能看到 verdict、degraded semantics、恢复路径或观测收口

## 7. Delivery And Release Governance

强证据：

- 安装、升级、回滚、发布或 readiness 被固化成模板、脚本或 workflow

## 8. Documentation And Tests As Governance Tools

强证据：

- 设计文档先行或同进
- 关键测试锁住行为边界

## 9. Evidence Limits

不要过度外推：

- 单作者仓库不能直接证明多人团队管理能力
- 短时间窗口不能直接证明长期稳定性
- 仓库治理质量不能直接证明市场结果
