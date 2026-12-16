# 2027 美赛备赛工作区 · MCM/ICM

zry、xzh、lzy 共用这份赛前训练库。点击自己名字所在行的链接即可开始，三个人都可以练习全部环节，每轮自行分工。

| 成员 | [训练 · 提炼经验](training/) | [建模 · 定义问题](modeling/) | [代码 · 验证结果](code/) | [写作 · 解释结论](writing/) |
| :-- | :-- | :-- | :-- | :-- |
| **zry** | [经验卡](training/zry/) | [模型笔记](modeling/zry/) | [实验记录](code/zry/) | [论文草稿](writing/zry/) |
| **xzh** | [经验卡](training/xzh/) | [模型笔记](modeling/xzh/) | [实验记录](code/xzh/) | [论文草稿](writing/xzh/) |
| **lzy** | [经验卡](training/lzy/) | [模型笔记](modeling/lzy/) | [实验记录](code/lzy/) | [论文草稿](writing/lzy/) |

**比赛提醒** · 北京时间 2027 年 1 月 29 日 06:00 开赛，2 月 2 日 09:00 停笔，10:00 前确保 COMAP 收到 PDF。最后一小时仅用于提交。详见[报名、赛程与交卷清单](docs/contest-2027.md)和 [COMAP 原文](https://contest.comap.com/undergraduate/contests/mcm/instructions.php)。

> 赛中禁止对外分享题面、思路和解答。这个仓库只用于备赛。个人子目录和 Git 分支都不提供保密隔离，正式比赛请使用仅三名队员可访问的独立环境。

## 第一轮怎么练

先在 [COMAP 历年题库](https://contest.comap.com/undergraduate/contests/mcm/previous-contests.php) 选一道题，约定本轮目录名，例如 `2025-C-r01`。每人只需在参与的工作区创建同名子目录。

1. **训练**　把一篇经验帖的链接或有权使用的笔记交给 [`$mcm-distill`](.agents/skills/mcm-distill/SKILL.md)，提炼一条可验证的做法。参照[示例卡](training/example-summary.md)。
2. **建模**　复制[模型说明](modeling/model.md)，把每个小问变成可计算的目标，标明输入、单位、基线和验证方法。把文件路径发给做实验的队友。
3. **代码**　复制[实验记录](code/run.md)，保存运行命令、指标和图表。请另一名队友按记录复跑，确认结论。
4. **写作**　复制[写作提纲](writing/outline.md)，把结论链接到实验记录。定稿前用 [`$mcm-summary-review`](.agents/skills/mcm-summary-review/SKILL.md) 对照正文检查摘要。
5. **复盘**　回到经验卡，记录哪条建议奏效、在哪些条件下失效。下轮轮换分工，再用另一道题检验。

## 一次协作示例

以 zry 编写模型说明为例。在准备存放仓库的目录中打开 PowerShell。已有本地副本时，进入仓库根目录，直接从第三行开始。其他队员把代号、工作区和任务名换成自己的即可。

```powershell
git clone https://github.com/ROYthr/2027MCM.git
Set-Location 2027MCM
git switch -c zry/2025-C-r01
New-Item -ItemType Directory -Path modeling/zry/2025-C-r01
Copy-Item modeling/model.md modeling/zry/2025-C-r01/model.md
```

写完后只暂存本次改动，检查差异，再推送分支并在 GitHub 上向 `main` 发起 Pull Request。

```powershell
git add modeling/zry/2025-C-r01/model.md
git diff --cached
git commit -m "model: 记录 2025 C 题的基线和验证方法"
git push -u origin HEAD
```

下一轮先切回 `main`，执行 `git pull --ff-only`，再新建分支。合并共享技能或模板前，建议由另一人按说明试用一次。

## 常用入口

- [训练区使用方法](training/) · 如何投喂资料、验证经验和添加团队 Skill。
- [AI 使用记录模板](writing/ai-log.md) · 从第一次使用翻译、代码补全或生成式工具时开始记。
- [COMAP 备赛资源](https://contest.comap.com/undergraduate/contests/resources/index.html) · [常见问题](https://contest.comap.com/undergraduate/contests/mcm/faq.php) · [2027 参赛说明](docs/contest-2027.md)。

本地原文放在个人训练目录的 `raw/`，私密信息放在根目录的 `private/`。需要时自行创建，两者都已写入 [.gitignore](.gitignore)。忽略规则只影响未跟踪文件，不能替代访问控制。
