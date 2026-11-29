# 《经济研究》定量论文写作 Skill

一套用于中文经济学论文写作与精修的 Codex 技能。适合改一段生硬的结果解释、梳理引言与贡献，也适合把经验分析自然地引向量化模型。根据公开发表的论文归纳，为独立写作工具。

例如，作者问“前面用月度数据，后面为什么要分时段模拟电价？”技能会先说明：即便月用电量相同，企业在峰时和谷时的用电分布仍会决定调价后的成本。这一理由适合写在经验结果结束、模拟设定开始的地方。[更多原创示例](references/reader-questions.md)

## 安装

从 GitHub 下载并解压 ZIP，将包含 `SKILL.md`、`agents`、`references` 的目录命名为 `economic-research-journal-writing`，放入用户目录下的 `.codex/skills/`。如果设置了 `CODEX_HOME`，则放入其 `skills/` 目录。打开新的 Codex 对话即可调用。

## 使用

> 请使用 $economic-research-journal-writing 精修下面两段。读者不清楚为什么从经验估计转到反事实。请结合前后文解释这一步，再给我一版可以直接放入论文的文字，保留现有模型、数值和引用归属。

如果只需要解释，可以直接问“为什么这里换了模型？”如果只想替换文字，可以说“只给我可替换段落”。表格口径、参数来源会影响答案时，请一并提供有关段落或表注。

[技能正文](SKILL.md) · [学习语料与来源](references/corpus-and-provenance.md) · [期刊体例参考](references/journal-requirements.md)

