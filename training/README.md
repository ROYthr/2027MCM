# 训练区 · 从美赛经验到团队 Skill

[首页](../README.md) · [zry](zry/) · [xzh](xzh/) · [lzy](lzy/) · [经验卡模板](card.md) · [示例](example-summary.md)

这里的训练是把别人的经验转成团队能反复使用、测试和修改的操作指南。每次投喂都会留下可读文件，无需训练模型参数。

## 第一次投喂

把公开经验帖链接、自己的摘记或获准使用的材料交给 Codex。原文可放在 `training/代号/raw/`，该目录不进 Git。分享时保留来源和自己的归纳，不上传未获授权的文章、论文全文、课程截图或私聊记录。

在仓库根目录打开 Codex，替换下面的代号和资料路径即可使用。若客户端没有列出技能，直接让它读取下方对应的 SKILL.md 并按说明执行。

```text
$mcm-distill 读取 training/xzh/raw/review.md，把其中关于选题的做法
整理到 training/xzh/choose-problem.md。区分作者观点和官方规则，
给出一项能在历年题上做的验证，标明什么情况下这条建议不成立。
```

只有链接但无法访问时，先提供有权使用的摘记。手动整理可直接复制 [card.md](card.md)。一张卡聚焦一个判断，便于以后单独修订。

## 怎样变成共享技能

1. 先选一道[历年题](https://contest.comap.com/undergraduate/contests/mcm/previous-contests.php)试做。记下原做法、改动、结果和失败情形，未试过的标为「待验证」。
2. 请队友用不同样例复现。如果建议相互矛盾，写明各自的适用条件。涉及规则的结论回查[官方说明](../docs/contest-2027.md)。
3. 确认可复用后，优先更新已有技能。确需新建时，在 `.agents/skills/mcm-主题英文名/SKILL.md` 写上与目录同名的 `name` 和说明触发时机的 `description`，正文写输入、步骤、输出、失效条件，链接回经验卡。
4. 在下面登记技能及用法，随分支提交。保留一个应该触发和一个不应触发的例子，供队友检查。

| 技能 | 什么时候调用 | 输出 |
| --- | --- | --- |
| [`$mcm-distill`](../.agents/skills/mcm-distill/SKILL.md) | 收到经验帖、讲座笔记或赛后复盘 | 标有来源和验证办法的经验卡 |
| [`$mcm-summary-review`](../.agents/skills/mcm-summary-review/SKILL.md) | 已有英文摘要和正文或实验结果 | 按证据核对的修改建议 |

例如「从这篇复盘提取写作方法」使用第一个技能，「这份摘要中的准确率与表 2 一致吗」使用第二个技能。
