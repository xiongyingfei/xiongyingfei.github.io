---
layout: page
title: 材料
---

## 课程项目

### 命题项目（基础 20 分，含加分最高 22 分）

实现一个 Java 程序分析工具。Lab-1（A1–A5）包含数据流分析与指针分析，Lab-2（B1–B2）包含符号执行。

**计入总评的命题项目分数 = 含加分的原分合计 ÷ 5。** 基础满分为 100 原分，折合 20 分。A5 附加部分和 B2 选做各最多加 5 原分，各折合最多 1 分。A5 实得分若已包含附加分，合计时直接使用该实得分。含加分最高为 110 原分，折合 22 分。

例如，原分合计为 100、105、110 时，分别计入总评 20、21、22 分。

[实验手册与代码模板](https://github.com/Flying2019/sa-lab-handout) 提供环境配置、构建与测试、提交格式和计分说明。

[软分课程项目一（简要）介绍](slides/sa_project_1_intro.pdf)

[Tai-e 介绍与入门](slides/Tai-e%20介绍与入门.pdf)

### Lab 截止日期与原分

| Lab | 任务 | 截止日期 | 原分 |
| --- | --- | --- | --- |
| [A1](https://github.com/Flying2019/sa-lab-handout/blob/main/docs/a1.md) | 过程内符号分析 | 2026/10/25 | 10 |
| [A2](https://github.com/Flying2019/sa-lab-handout/blob/main/docs/a2.md) | 过程间符号分析 | 2026/11/01 | 10 |
| [A3](https://github.com/Flying2019/sa-lab-handout/blob/main/docs/a3.md) | 过程内指针分析 | **(upd) 2026/11/15** | 10 |
| [A4](https://github.com/Flying2019/sa-lab-handout/blob/main/docs/a4.md) | 上下文敏感指针分析 | 2026/11/15 | 10 |
| [A5](https://github.com/Flying2019/sa-lab-handout/blob/main/docs/a5.md) | 符号分析与指针分析的组合 | 2026/11/22 | 基础 20，附加最多 5 |
| [B1](https://github.com/Flying2019/sa-lab-handout/blob/main/docs/b1.md) | 符号执行 | **(upd) 2026/12/06** | 40 |
| B2（选做） | 数组符号执行 | 2026/12/20 | 附加最多 5 |

### 自选项目（20 分）

利用所学知识完成具有一定实用价值的程序分析工具，助教根据代码和文档质量评分。

- **2026 年 12 月 22 日 13:00 截止。** 在[自选项目提交问卷](https://v.wjx.cn/vm/QxNmeEt.aspx)中只需提交一个公开的 GitHub 仓库链接，仓库内须包含人类可读的项目报告。
- **按时提交问卷**时，根据截止时间前的 commit 评分。提交问卷后，仍可在截止时间前继续向仓库提交 commit。
- **迟交问卷**时，根据提交问卷前的 commit 评分。从截止时间起，迟交不超过 24 小时（含恰好 24 小时），项目原分乘以 0.90。迟交超过 24 小时且不超过 48 小时，原分乘以 0.85。此后每多进入一个 24 小时段，系数再降 0.05，最低为 0.60。按时提交的系数为 1，展示加分另计。

如需参加现场展示，请于 **2026 年 11 月 29 日 23:59 前**提交[自选项目展示报名问卷](https://v.wjx.cn/vm/QoI33e3.aspx)。展示名额最多 20 人，按问卷提交顺序先到先得。逾期未提交问卷，默认视为不参加展示。根据展示质量给予附加分，最高 5 分。

按目前的[教学计划](lectures.html#teaching-plan)，10 月 13 日介绍课程项目，12 月 22 日、12 月 24 日安排课程项目报告。

## 参考书与讲义

- 《编译原理》，Aho 等：适合作为基础参考，涉及本课程的内容较少。
- [Lecture Notes on Static Analysis](https://cs.au.dk/~amoeller/spa/)，Moller、Schwartzbach：易懂且持续更新，主要覆盖基于抽象解释的分析。
- [Program Analysis](https://cmu-program-analysis.github.io/)，Aldrich、Le Goues、Padhye：覆盖范围与本课程接近，可配合课程学习。
- 《Introduction to Static Analysis》，Rival、Yi：更系统地介绍抽象解释，推荐给希望深入学习的同学。
- [Program Analysis: An Appetizer](https://arxiv.org/ftp/arxiv/papers/2012/2012.10086.pdf)，Nielson 等；同一批作者另著有《Principles of Program Analysis》，后者不建议作为初学入门材料。
- 《Principles of Abstract Interpretation》，Cousot：全面介绍抽象解释，数学要求较高，不建议作为初学入门材料。
- 《Decision Procedures: An Algorithmic Point of View》，Daniel Kroening、Ofer Strichman：约束求解算法的经典教材。

## 其他课程

- [南京大学《软件分析》](https://tai-e.pascal-lab.net/lectures.html)：提供视频与课件，可辅助理解基于抽象解释的分析技术。Tai-e 框架来自南大团队。
- [国防科技大学《程序分析》](https://www.educoder.net/classrooms/7759/)：陈立前老师讲授，与上一门课的内容互补。

往年课程材料可从[课程主页的历史课件](./#previous-offerings)访问。
