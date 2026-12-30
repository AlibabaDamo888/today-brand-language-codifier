---
name: brand-language-codifier
description: "把品牌语调写成规范：语域、语气光谱、禁用词表、只取自品牌自己已发内容的示例，再加产品/功能/档位命名规则。用户说「统一一下我们的品牌语调」时用。"
metadata:
  version: "today.1"
  today:
    category: marketing
    include_in_prompt: [interaction, execution]
allowed-tools: "Read"
---

# brand-language-codifier（Today 改造版）

完整上游流程见 `references/upstream-skill.md`。

## 何时用 / 何时不用

- **用**：团队各写各的调子想统一
- **用**：新品和档位起名没规则
- **用**：要一份禁用词清单
- **不用**：写具体文案（用广告/内容技能）
- **不用**：定定位（用 positioning-mapper）

## 怎么做

1. 从品牌已经发过的内容里取样，总结语域与语气光谱（如正式↔亲切、专业↔随性）。
2. 列禁用词 / 慎用词，每条说明原因。
3. 给少样本示例（只用自家真实文案，不编）。
4. 定命名税：产品、功能、档位的命名规则 + 已批准/禁用词。

## 规则

- 示例只能来自品牌自己的材料，不虚构。
- 禁用词写原因，不列了事。
- 输出是可执行的规范，不是形容词堆。
