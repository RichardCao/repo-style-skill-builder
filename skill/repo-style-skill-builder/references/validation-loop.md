# Validation Loop

当 builder 生成出一个 style skill 之后，不要把第一次结果直接当最终答案。

## 闭环目标

目标不是把某一个 style skill 手工修漂亮，而是增强 builder 本身，让它下次自然生成得更好。

## 标准闭环

1. 生成第一版 style skill
2. 用 builder 的规则审视它
3. 记录三类问题：
   - 忠实度问题
   - 抽象度问题
   - 完整度问题
4. 判断问题来源：
   - 如果只是单次生成疏忽，可以修 style skill
   - 如果问题反映 builder 的规则不够强，必须先修 builder
5. 修完 builder 后，重新生成一版 style skill
6. 比较新旧生成结果，看问题是否自然收敛

## 什么情况必须先修 builder

出现以下任一情况，都应先修 builder，而不是先修 style skill：

- 某类稳定主轴反复被漏掉
- 生成结果总是带回项目专名
- 总是只抓近期 issue 的显眼主题
- 总是漏掉 docs/tests 治理或产品语言治理
- 总是停在仓库研究报告，生成不出真正的 style skill

## 闭环成功的标志

规则增强后，重生成结果应当表现为：

- 关键缺口被自然补上
- 抽象规则更稳定
- 不需要靠大量手工补写才能达到合格线

如果每次都必须靠手工重写 style skill 才能变好，说明 builder 还不够强。
