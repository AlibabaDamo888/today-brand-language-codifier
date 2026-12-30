# today-brand-language-codifier

```yaml
skill: brand-language-codifier
repo: https://github.com/AlibabaDamo888/today-brand-language-codifier
for: Today (todayai.cn) local skill
category: marketing
what: "把品牌语调写成规范：语域、语气光谱、禁用词表、只取自品牌自己已发内容的示例，再加产品/功能/档位命名规则。"
use_when:
  - "团队各写各的调子想统一"
  - "新品和档位起名没规则"
  - "要一份禁用词清单"
not_for:
  - "写具体文案（用广告/内容技能）"
  - "定定位（用 positioning-mapper）"
triggers:
  - "统一一下我们的品牌语调"
  - "起名有没有规则"
  - "列个禁用词表"
  - "写个语气指南"
skill_path: ~/.today/skills/user/brand-language-codifier/SKILL.md
install: |
  git clone https://github.com/AlibabaDamo888/today-brand-language-codifier.git ~/.today/skills/user/brand-language-codifier
commands:
  - "读 references/upstream-skill.md 的完整流程（aaron-he-zhu/aaron-marketing-skills）"
input: "品牌已发布内容、产品与档位信息"
output: "品牌语调规范 + 命名规则"
runtime: "纯提示词"
upstream: https://github.com/aaron-he-zhu/aaron-marketing-skills
upstream_stars: "3330"
upstream_license: Apache-2.0
license: Apache-2.0
modified_from_upstream: true
```

> 上面这段是给 AI 读的固定摘要（字段固定、可直接解析）；下面是人读的说明。

改自 [aaron-he-zhu/aaron-marketing-skills](https://github.com/aaron-he-zhu/aaron-marketing-skills)（2026-12-28：3330 ★ · Apache-2.0 · 最近更新 2026-12-28）。

## 装上就能用

```bash
git clone https://github.com/AlibabaDamo888/today-brand-language-codifier.git ~/.today/skills/user/brand-language-codifier
```

「按我们已发的内容整理一份品牌语调和禁用词表」。

## 实测（2026-12-28，Today Linux 沙箱）



## 目录

```
.gitignore
LICENSE
NOTICE.md
SKILL.md
references/skill-contract.md
references/tale-benchmark.md
references/upstream-skill.md
```

## 致谢

- 上游：[aaron-he-zhu/aaron-marketing-skills](https://github.com/aaron-he-zhu/aaron-marketing-skills)

## 许可证

Apache-2.0，见 `LICENSE`。
