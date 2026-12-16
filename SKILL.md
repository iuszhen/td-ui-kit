---
name: td-ui-kit
description: |
  TDesign 移动端设计规范（v0.17）。用于按 TDesign 规范生成移动端页面、校对设计规范符合度、
  查询设计 token / 组件 / 页面模式 / 组件缺口。
  当用户要求「按 TDesign 规范做页面」「用 TDesign 组件」「查设计规范」
  「页面要符合腾讯设计规范」「TDesign 移动端」时使用。
  覆盖 54 个组件、144 个设计变量、11 种页面模式、7 类组件缺口、TVision 图表库。
---

# td-ui-kit — TDesign 移动端设计规范

**先读 `01-rules/RULES.md`。** 12 条硬约束，违反任何一条产出都不合格。

---

## 怎么用这份规范

按顺序读，**不要一次全读**（`ALL-ICONS.json` 有 5 万字符，按需再读）：

| 文件 | 什么时候读 |
|---|---|
| `01-rules/RULES.md` | **必读** —— 12 条硬约束 + 总纲 |
| `02-tokens/tokens.json` | **必读** —— 设计值（颜色/字号/间距） |
| `03-components/components.json` | **必读** —— 54 个组件 + 变体 |
| `03-components/classnames.json` | **必读** —— 官方 t-* 类名 |
| `05-gaps/GAPS.md` | **必读** —— 7 类组件缺口 |
| `04-patterns/PATTERNS.md` | 拼页面时 |
| `03-components/icons/ALL-ICONS.json` | **要选图标时**（5 万字符，平时不读） |
| `03-components/icons/official-paths.json` | 要写图标 SVG 时 |
| `03-components/VUE-MAPPING.md` | 要写 Vue 时 |
| `03-components/TVISION.md` | **要图表时** |

---

## 三条必记

1. **图只看一次，先转成文字清单** —— 对着清单写代码，别反复读图
2. **清单几个字段，页面就得几个** —— 不许漏、不许加、不许改名（R0）
3. **直接给结果** —— 不描述过程

---

## 遇到问题查哪里

| 问题 | 查哪 |
|---|---|
| 这个颜色用什么变量 | `tokens.json` → `semantic.$sceneMap` |
| 间距用什么变量 | `tokens.json` → `spacing`（`--td-comp-*`） |
| 这个场景用哪个组件 | `04-patterns/PATTERNS.md`（11 个模式都有对照表） |
| 组件变体怎么选 | `components.json` → 每个组件的 `recommended` |
| 图标叫什么名字 | `03-components/ICONS.md` 第四节 |
| 图表怎么画 | `03-components/TVISION.md`（用 TVision，不要 div 硬画） |
| 这个组件库里没有？ | `05-gaps/GAPS.md` → 标 🚧 |

---

## 产出要求

```
output/<页面名>/
├── index.html        # 可交互原型（单文件，不套手机壳，100% 宽）
├── vue/              # 用 tdesign-mobile-vue
├── FIELDS.md         # 字段清单（字段完整性的凭证）
└── UI-REQUEST.md     # 缺口清单（没有写「无」）
```

---

## 绝对不要做

- ❌ 发明设计值（颜色/字号/间距都要走 token）
- ❌ 用 div 手搓组件（用 `t-*` 类名）
- ❌ 漏字段 / 编字段 / 改字段名
- ❌ 反复读图、反复描述截图
- ❌ 用 div 硬画图表（用 TVision）
- ❌ 套手机壳（页面 100% 宽铺满浏览器）
