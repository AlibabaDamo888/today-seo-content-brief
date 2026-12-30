# today-seo-content-brief

```yaml
skill: seo-content-brief
repo: https://github.com/AlibabaDamo888/today-seo-content-brief
for: Today (todayai.cn) local skill
category: seo
what: "写 SEO 内容简报：每节字数、关键词放置、H 标签与 meta 规则、要覆盖的问题、内链位置、必须有的独特信息。"
use_when:
  - "要把一篇 SEO 文章交给写手或 AI 写"
  - "写前先对齐要覆盖什么"
  - "优化已有页面的重写简报"
not_for:
  - "直接写全文（交给博客写作技能）"
  - "只做关键词调研"
triggers:
  - "写个内容简报"
  - "这篇文章要覆盖什么"
  - "出个 outline brief"
  - "给写手的要求清单"
skill_path: ~/.today/skills/user/seo-content-brief/SKILL.md
install: |
  git clone https://github.com/AlibabaDamo888/today-seo-content-brief.git ~/.today/skills/user/seo-content-brief
commands:
  - "读 references/upstream-skill.md 的完整流程（AgriciDaniel/claude-seo）"
input: "目标关键词、站点与受众信息"
output: "内容简报（大纲、关键词、meta、内链、差异化要求）"
runtime: "纯提示词"
upstream: https://github.com/AgriciDaniel/claude-seo
upstream_stars: "37138"
upstream_license: MIT
license: MIT
modified_from_upstream: true
```

> 上面这段是给 AI 读的固定摘要（字段固定、可直接解析）；下面是人读的说明。

改自 [AgriciDaniel/claude-seo](https://github.com/AgriciDaniel/claude-seo)（2026-12-28：37138 ★ · MIT · 最近更新 2026-12-24）。

## 装上就能用

```bash
git clone https://github.com/AlibabaDamo888/today-seo-content-brief.git ~/.today/skills/user/seo-content-brief
```

「给『新加坡公司注册』写一份内容简报」。

## 实测（2026-12-28，Today Linux 沙箱）



## 目录

```
.gitignore
LICENSE
LICENSE.txt
NOTICE.md
SKILL.md
references/excluded-domains.md
references/keyword-density.md
references/page-type-templates.md
references/upstream-skill.md
```

## 致谢

- 上游：[AgriciDaniel/claude-seo](https://github.com/AgriciDaniel/claude-seo)

## 许可证

MIT，见 `LICENSE`。
