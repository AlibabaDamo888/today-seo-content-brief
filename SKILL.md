---
name: seo-content-brief
description: "写 SEO 内容简报：每节字数、关键词放置、H 标签与 meta 规则、要覆盖的问题、内链位置、必须有的独特信息。用户说「写个内容简报」时用。"
metadata:
  version: "today.1"
  today:
    category: seo
    include_in_prompt: [interaction, execution]
allowed-tools: "Read, Write"
---

# seo-content-brief（Today 改造版）

完整上游流程见 `references/upstream-skill.md`。

## 何时用 / 何时不用

- **用**：要把一篇 SEO 文章交给写手或 AI 写
- **用**：写前先对齐要覆盖什么
- **用**：优化已有页面的重写简报
- **不用**：直接写全文（交给博客写作技能）
- **不用**：只做关键词调研

## 怎么做

1. 定目标关键词、读者与意图，找前 3–5 个竞品页面看覆盖了什么。
2. 列大纲：H2/H3 建议标题、每节字数、要答的问题。
3. 标关键词位置：标题、首段、H2、meta；给 title/meta description 草稿。
4. 写差异化要求：必须有的独特信息、数据、经验点、内链。

## 规则

- 标题不写骗点击的，描述不堆词。
- 字数给范围不给死数。
- 要求写手不确定的数字要标出处。
