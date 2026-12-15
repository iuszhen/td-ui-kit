# TVISION — 图表组件库

**TDesign 基础组件库里没有图表。要做图表，用 TVision。**

---

## 事实

| 项 | 值 |
|---|---|
| 名称 | TVision |
| 性质 | 腾讯多团队协同建设的图表组件库 |
| 设计语言 | **继承 TDesign 设计体系** |
| 规模 | **20 大类、70+ 小类图表** |
| 深色模式 | 支持 |
| 在 TDesign 中领用 | `https://tdesign.tencent.com/source?tab=web-chart` |

### 资源链接

| 平台 | 地址 |
|---|---|
| TDesign 官网 | `https://tdesign.tencent.com/source?tab=web-chart` |
| Figma 社区 | `https://www.figma.com/community/file/1202507505468414219` |
| Sketch | `https://codesign.qq.com/s/Mx86jz7LOL9brz3` |
| 即时设计 | `https://js.design/community?category=detail&type=resource&id=64b7a7ac64a907c86b6ced06` |

---

## 一、什么时候用 TVision

| 场景 | 用什么 | 说明 |
|---|---|---|
| 折线图 | TVision | 趋势 |
| 柱状图 / 条形图 | TVision | 对比 |
| 饼图 / 环图 | TVision | 占比 |
| 面积图 | TVision | 累积趋势 |
| 雷达图 | TVision | 多维 |
| 仪表盘 | TVision | 指标 |
| 漏斗图 | TVision | 转化 |
| 地图 | TVision | 地域分布 |
| 散点图 | TVision | 相关性 |
| 热力图 | TVision | 密度 |

**不用 TVision 的**：

| 场景 | 用什么 | 为什么不用 TVision |
|---|---|---|
| 指标卡片（数字+名称） | `Cell` / 自绘 | 不是图表 |
| 进度条 | `Progress` | 基础组件里有 |
| 倒计时 | `CountDown` | 基础组件里有 |
| 迷你趋势线（sparkline） | 看情况 | 极小的可以自绘 |

---

## 二、图表配色要接 TDesign token

TVision 的**设计语言继承 TDesign**，所以颜色要和页面其他部分一致。

| 用途 | 用什么 |
|---|---|
| 主色（第一条序列） | `--td-brand-color` |
| 辅助色 | 用官方扩展色（cyan / purple / yellow / pink） |
| 坐标轴线 / 网格线 | `--td-component-stroke` |
| 轴标签文字 | `--td-text-color-secondary` |
| 标题 | `--td-text-color-primary` |
| 背景 | `--td-bg-color-container` |

```jsx
// 颜色示例（来自 TDesign 官方色板）
series={[
  { type: 'bar', dataKey: 'sales', label: '销售额', color: '#0052D9' },  // 品牌蓝
  { type: 'line', dataKey: 'order', label: '订单数', color: '#2BA471' }  // 功能绿
]}
```

**规范要求**：颜色走 token，不要自己挑色（和 R2 一致）。

---

## 三、移动端的图表尺寸

| 项 | 要求 |
|---|---|
| 高度 | 图表本身 200~280px 比较舒服（别太高） |
| 宽度 | `100%` 跟着容器走（TVision 支持 `flex` / `width`） |
| 内边距 | 和卡片一致：`--td-comp-paddingTB-l` `--td-comp-paddingLR-l` |
| 轴标签字号 | ≥ 12px（`--td-font-size-body-small`） |
| 图例 | 移动端建议放顶部或底部，别盖住数据 |

**移动端坑**：图表太宽会横向溢出，**必须**给容器 `width: 100%` 且加 `overflow-x: hidden`。

---

## 四、AI 生成时的处理流程

```
需求里出现「图表 / 折线 / 柱状 / 饼图 / 数据看板」
  ↓
① 先在 GAPS.md 查（GAP-007）
  ↓
② 标 🚧 写进 UI-REQUEST，注明：用 TVision
  ↓
③ 不要自己画：
   ❌ 用 div + 边框拼一个柱状图
   ❌ 用数字代替图表（R6 违规）
   ✅ 在 HTML 里用 TVision 的占位结构 + 说明
```

### HTML 原型里怎么表示图表

```html
<!-- ✅ 正确：用占位 + 标注，说明这是 TVision 图表 -->
<div class="chart-placeholder" style="height: 240px">
  <span>📊 销售趋势（TVision · 折线图）</span>
</div>
```

不要用 CSS 硬画一个看着像图表的假东西——**宁可留占位**。

---

## 五、和基础组件的关系

| | TDesign 基础组件 | TVision |
|---|---|---|
| 数量 | 54（我们的 components.json） | 20 大类 70+ |
| 来源 | tdesign-mobile-vue | 腾讯多团队 |
| 设计语言 | TDesign | 继承 TDesign |
| 图标 | 2362 | — |

**一句话**：基础组件用 `components.json`，图表用 TVision。

---

## 备注

TVision 不在我们的 `components.json` 里，因为它不是 `tdesign-mobile-vue` 的一部分。
如果之后要导出 TVision 的组件清单，可以另建文件（如 `tvision-components.json`）。
