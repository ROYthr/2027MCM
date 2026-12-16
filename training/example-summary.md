# 经验卡 · 摘要里的数值能否在正文找到

来源为 [COMAP 2027 说明第 VI 节](https://contest.comap.com/undergraduate/contests/mcm/instructions.php) 的 Summary Sheet 写作建议。官网建议在完成分析后写摘要，突出方法和主要结论。下面的核对方法是队内练习设计，尚未在历年题上试用。

## 做法

在主结果已经形成后，给每个摘要结论找一处正文证据。核对对象、单位、基线、数据范围与误差指标。若题目要求定性建议，则核对理由与限制，不强加百分比。

## 练习样例

假设正文表 2 记录了同一测试集上基线 MAE 为 10 分钟、候选模型为 8 分钟。摘要草稿称“准确率提升 20%”。

- 问题在于 MAE 衡量误差，无法从它推导准确率。
- 可改成 “On the test set, the model reduced mean absolute error from 10 to 8 minutes relative to the baseline.”
- 相对误差降幅为 (10 − 8) / 10 = 20%。基线为零时不能这样算。

这些数字仅用于演示。换一份历年题模拟稿，统计修改前后缺乏证据或指标不一致的摘要句数，并请队友复核。相关技能为 [mcm-summary-review](../.agents/skills/mcm-summary-review/SKILL.md)。
