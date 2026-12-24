# 定时任务提示词生成器 · GitHub 调研

最接近的项目是 [github-trending-weekly-skill](https://github.com/zuifanqumingzi/github-trending-weekly-skill)。它已经解决了「问清偏好、拼好提示词、交给不同产品」的问题。本次检索还没有找到同时面向豆包、千问和 Codex，能按兴趣生成「领域动态 + 热点项目」任务描述的完整实现。

建议把 **Skill 的运行位置** 和 **定时任务的执行位置** 分开。例如在 Codex 里说「帮我写一个豆包任务，每天关注 Agent 动态和热门项目」，得到一段能独立执行的中文指令。豆包执行时无需读取这份仓库。更换产品可以沿用选题条件，调整交付格式和可用工具。

## 最值得借鉴的项目

| 项目与核对材料 | 解决的问题 | 对本项目的启发 |
| --- | --- | --- |
| [GitHub Trending 周报 Skill](https://github.com/zuifanqumingzi/github-trending-weekly-skill/blob/master/SKILL.md) | 按时间、条数、语言、关注领域拼装任务，有[豆包接入说明](https://github.com/zuifanqumingzi/github-trending-weekly-skill/tree/master/docs) | 复用这一组织思路。[模板](https://github.com/zuifanqumingzi/github-trending-weekly-skill/blob/master/references/automation-template.md)预设了 WorkBuddy 本地目录，生成给聊天产品的文本要去掉此类依赖。 |
| [VincentShipsIt/loops](https://github.com/VincentShipsIt/loops) | 为 Codex 和 Claude 提供周期任务草稿，分开管理应用设置和任务正文 | 时间、环境与正文可拆开填写。单输入框再合成一段话。 |
| [ozbekburak/awesome-llm-tasks](https://github.com/ozbekburak/awesome-llm-tasks) | 包含 AI 新闻和 Hacker News 摘要等短指令 | 适合学习一句话输入的写法，生成时补全核验、去重与失败处理。 |
| [frankzch/ai-news-skill](https://github.com/frankzch/ai-news-skill/blob/main/README.md) | 汇集官方发布、社区讨论、论文与 GitHub Trending，生成 AI 简报 | 将发现线索和核实事实分开。可用社区找项目，再回到项目主页和原始公告核对。 |
| [vancaptain/github-trending-daily](https://github.com/vancaptain/github-trending-daily) | 保存榜单范围、抓取时间、名次和今日新增 Star | 热度需要带时间范围的证据。仅有累计 Star 时无法判断近期增长。 |
| [guide-benchmark-monitor](https://github.com/zhangxiaoqiang1991/guide-benchmark-monitor) | 在豆包 Work 和 Codex 下配置持续监控，依赖外部服务和授权 | 创建任务、写表、发送结果是独立动作。只要求写 SP 时，交付文本即可。 |

检索覆盖 GitHub 仓库名、描述和公开文档，关键词包括「豆包 定时任务」「千问 定时任务」「跨平台 定时任务 skill」、`scheduled tasks prompts`、`codex automations templates` 和 `daily digest github trending skill`。千问方向还找到了[千问办公实战蓝皮书](https://github.com/6ackpacks/QwenOfficeGuide)，属使用教程。以上为文档和模板对比，未在各客户端实测。办公版与普通对话入口的能力需要分别核对。

## 当前仓库能保留什么

[现有配置](../config/research.json)关注四个框架仓库和 arXiv，回看 72 小时，每日最多两个主题。[采集逻辑](../src/research.py)给版本发布至少 10 分，论文 3 分。若两条新版本同时入选，就没有论文位置，也没有机制发现名单外的热门项目。

建议保留 Agent 工程关键词、原始链接、事实与推断分离和无更新时留空的原则。把四个仓库降为观察清单，给「发生了什么」和「哪些项目近期受关注」分别留出位置。前者看事件日期，后者看热度证据。一个老项目今天登榜可以入选热点，但不能写成今天发布。

## 试用场景

查看 [Skill 入口](../skills/scheduled-task-writer/SKILL.md) 和 [豆包、千问与 Codex 的完整任务描述](../skills/scheduled-task-writer/references/agent-examples.md)。三个示例沿用原仓库的北京时间 07:15，分别给动态和项目保留名额。
