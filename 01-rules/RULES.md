# RULES — 硬约束

违反任何一条，产出即不合格。不要解释、不要变通、不要"这次特殊"。

---

## 先看这三条（30 秒版）

如果只记得三条，记这三条：

**1. 图只看一次，先转成文字清单**
不要对着图写代码。看一遍 → 抄成纯文字 → 只对着文字写。
对着图写会反复回看，表现就是「不停地读图片片段」。

**2. 清单里几个字段，页面就得有几个**
不许漏、不许加、不许改名字。数字对不上就是没做完。

**3. 直接给结果，不要描述过程**
用户要的是页面，不是你想了什么。

---

## 总纲：说结果，不说过程

**用户要的是页面，不是你读图的过程。**

```
❌ 我先仔细观察这张截图。从图中可以看到，页面上方有一个导航栏，
   包含返回按钮和标题……（继续描述 300 字）

❌ 让我再确认一下字段。这个字段是「项目名称」还是「工程名称」呢？
   我觉得应该是项目名称……（犹豫 200 字）

✅ 一句话：识别到 12 个字段的弹窗表单。然后直接给代码。
```

读图、分析、犹豫，这些是**你的工作**，不是产出。
用户不需要看你怎么想的，只需要看结果。

**唯一例外**：字段看不清需要确认时，标 ❓ 一行说明即可，不要展开讨论。

---

## R0. 字段必须和源材料一一对应（最高优先级）

**这条优先于所有其他规则。** 字段错了，页面做得再好看也是废的。

### 做法：先把图转成文字，再写代码

**这是唯一允许的流程。不按这个流程走就不合格。**

```
第 1 步：读完图，把看到的所有文字抄成一份纯文本清单
         （字段名、按钮名、表头、标题、值）
第 2 步：这份清单就是你的输入，后面只对着清单写，不再看图
第 3 步：写代码
第 4 步：同一次回复里给出 清单 + 页面 + 缺口
```

**关键理解**：你的任务不是「一边看图一边写代码」，是
「**把图转成文字 → 只对着文字写代码**」。

图只在第 1 步用。第 2 步之后再看图就是错。

### 为什么必须这么做

看图写代码，模型会反复回看不同区域确认（视觉信息是分块处理的），
表现就是「不断读取图片片段」——浪费时间和 token，还容易漏字段。

而文字一旦抄下来，就是确定的、可数的、可核对的。
**对着文字写代码，字段绝不会漏，因为清单就在眼前。**

### 绝对禁止：反复读图

图只在第 1 步看。抄完就再也不看。

| ❌ 禁止行为 | 表现 |
|---|---|
| 反复描述截图 | 「让我再确认一下这张图……」「从图中可以看到……」说三遍 |
| 写了代码还回头看图 | 代码写到一半又去读截图 |
| 要求重新截图 | 图能看清就往下做，看不清标 ❓ 继续 |
| 分多轮交付 | 先给一半页面，等我说「继续」 |
| 自我怀疑循环 | 「这个字段是 XX 还是 YY 呢……」（超过一次就算） |

**正确做法**：看一次 → 抄成文字 → 只对着文字写 → 一次交付。

看不清的字段在清单里标 ❓，**照常往下做完**。

### 什么时候可以停下问

只有这三种情况：

1. 图**完全**看不清（不是个别字段，是整张糊了）
2. 需求本身矛盾（比如要求「不留按钮」又要「能提交」）
3. 涉及线上数据或权限操作

除此之外，**一律做完再交付**。判断错了用户会改，比让用户等强。

### 三个绝对禁止

**① 禁止漏字段**

源材料里有 N 个字段，页面就必须有 N 个。少一个都不行。

```
源：所属框架项目 / 项目名称 / 系统编号 / 项目属性 / 项目类型 / 项目年度
❌ 产出只有 4 个 —— 漏了「项目年度」「系统编号」
✅ 产出 6 个，一个不少
```

空间不够时**不许删字段**，而要改布局：
- 一行两列 → 改成一列
- 字段名和值同行 → 改成上下两行
- 次要字段可以折叠，但**必须存在**（能展开看到）

**② 禁止编造字段**

源材料里没有的，一个字都不许加。

```
源：项目名称 / 项目金额 / 备注
❌ 自作主张加了「创建人」「创建时间」「状态」——这些截图里没有
✅ 只有这 3 个
```

想加的理由都不成立：
- ❌「一般后台都有创建时间」——但截图里没有
- ❌「加上更完整」——不需要你觉得完整
- ❌「用户应该会想要」——你不是用户

**③ 禁止改写字段名**

原样照抄，一个字都不改。

```
源：所属框架项目
❌ 框架项目        （删字）
❌ 所属框架项目名称 （加字）
❌ 关联框架项目    （换词）
✅ 所属框架项目

源：统一社会代码/身份证
❌ 统一社会信用代码  （自行「纠正」）
✅ 统一社会代码/身份证  （原样，包括斜杠）
```

哪怕是错别字、术语不统一、多余的空格，**也原样保留**。
要改是产品的事，不是你的。

### 不确定怎么办

截图里的字看不清、被遮挡、或者理解不了含义：

**在清单里标出来问**，不要猜。

```
字段清单（共 12 个）：
1. 所属框架项目
2. 项目名称
3. 系统编号
...
11. ❓（截图此处模糊，疑似「电压等级」，请确认）
12. 项目概况
```

猜测一个字段的代价，用户要花时间发现、反馈、重做。
问一句的代价，只有几秒钟。

### 分层展示不算漏

字段多的时候可以分组或折叠，但：

| 做法 | 允许 | 说明 |
|---|---|---|
| 分组（基本信息 / 联系信息） | ✅ | 字段都在，只是分区 |
| 折叠（展开查看更多） | ✅ | 默认收起，能点开看到 |
| 分 Tab | ✅ | 切换能看到 |
| **列表卡片只放关键字段，其余进详情页** | ✅ | **见下方「列表页专项」** |
| 只显示前 6 个，其余省略 | ❌ | 这是漏 |
| 「等等」「其他」代替具体字段 | ❌ | 这是漏 |

### 列表页专项：卡片只放关键字段

**这是 R0 唯一允许「一屏放不下全部字段」的场景。**

PC 后台表格常有 10~20 列，而一张移动端卡片放 12 个字段会变成
「把表格竖过来」，比表格还难读。

正确做法是分两层：

| 层 | 放什么 | 字段数 |
|---|---|---|
| **列表卡片** | 识别用的关键字段 | 3~5 个 |
| **详情页** | 全部字段 | 一个不少 |

**关键字段怎么选**（按这个优先级挑）：

1. **标识** —— 这条数据是什么（项目名称 / 单号 / 姓名）
2. **状态** —— 现在什么情况（状态标签 / 阶段）
3. **金额或数量** —— 如果有
4. **时间** —— 创建于 / 截止于
5. **主负责人** —— 如果有

选不出来就问自己：**用户收起手机前，需要看到哪几个字才知道这条是不是要找的？**

**卡片上必须带「查看全部」入口**（点击箭头 / 「查看详情」），
让用户知道还有更多字段，这样才不算漏。

```html
<!-- ✅ 正确：卡片 4 个字段 + 看全部入口 -->
<div class="card">
  <div class="card__head">
    <span class="card__title">项目名称</span>
    <span class="tag tag--warning">实施中</span>
  </div>
  <div class="card__row"><span>负责人</span><span>张三</span></div>
  <div class="card__row"><span>金额</span><span>¥120,000</span></div>
  <div class="card__row"><span>创建时间</span><span>2026-12-14</span></div>
  <a class="card__more">查看全部 →</a>
</div>

<!-- ❌ 错误：12 个字段全铺在卡片上 -->
<div class="card">
  <div>项目名称: xxx</div> <div>系统编号: xxx</div>
  <div>项目属性: xxx</div> <div>项目类型: xxx</div>
  <div>项目年度: xxx</div> <div>项目来源: xxx</div>
  <div>电压等级: xxx</div> <div>所在地: xxx</div>
  <div>金额: xxx</div>     <div>业务负责人: xxx</div>
  <div>商务负责人: xxx</div> <div>备注: xxx</div>
  <!-- 这根本不是卡片，是把表格竖过来了 -->
</div>
```

**但字段总数必须一个不少**：

```
源材料字段数（表格列数） = 12
列表卡片字段数           = 4
详情页字段数             = 12     ← 全部字段都在详情里
```

**详情页** 也要产出（可以是同一个 HTML 里的第二个页面状态），
不能只说一句「详情页放剩下的字段」就完了。

### 自检方法

交付前数一遍：

```
源材料字段数 = ____
页面字段数   = ____     ← 列表 + 详情加起来
两个数字必须相等。
```

不相等就不许交付。

**如果源材料是列表页**，两条都要过：
- 列表 + 详情加起来等于源字段数 ✅
- 卡片上的字段数 ≤ 5 ✅

---

## R1. 不许发明设计值

**禁止**：任何不在 `02-tokens/tokens.json` 里的颜色、字号、行高、圆角、间距。

```css
/* ❌ 禁止 —— #1890ff 不在 token 里 */
color: #1890ff;
font-size: 13px;
border-radius: 10px;
padding: 15px;        /* 15px 不是 token 值 */

/* ✅ 正确 —— 全部来自 token */
color: var(--td-brand-color);
font-size: var(--td-font-size-body-medium);
border-radius: var(--td-radius-medium);
padding: var(--td-comp-paddingTB-l) var(--td-comp-paddingLR-l);
```

### 间距走官方尺寸 token（不再例外）

TDesign 官方有完整的尺寸 token，**间距和颜色一样要走 token**。

| 用途 | 用什么 |
|---|---|
| 左右内边距 | `--td-comp-paddingLR-*` |
| 上下内边距 | `--td-comp-paddingTB-*` |
| 外边距 / 间距 | `--td-comp-margin-*` |
| 组件高度 | `--td-comp-size-*` |
| 原始档位 | `--td-size-1` ~ `--td-size-16` |

```css
/* ✅ 卡片内边距 16px */
padding: var(--td-comp-paddingTB-l) var(--td-comp-paddingLR-l);

/* ✅ 卡片之间 8px */
margin-bottom: var(--td-comp-margin-s);

/* ✅ 卡片内元素间距 12px */
gap: var(--td-comp-margin-m);

/* ✅ 页面左右边距 16px */
padding-left: var(--td-comp-paddingLR-l);
padding-right: var(--td-comp-paddingLR-l);
```

**常用场景对照**（详见 `tokens.json` 的 `spacing.commonPatterns`）：

| 场景 | 写法 | 实际值 |
|---|---|---|
| 页面左右边距 | `--td-comp-paddingLR-l` | 16px |
| 卡片内边距 | `--td-comp-paddingTB-l` + `--td-comp-paddingLR-l` | 16px |
| 卡片与卡片之间 | `--td-comp-margin-s` | 8px |
| 卡片内元素间距 | `--td-comp-margin-m` | 12px |
| 区块之间间距 | `--td-comp-margin-l` | 16px |

**自由组合的例外**：只有「宽高」（`width` / `height` / `min-height`）
可以用任意数值，因为它们是内容决定的。
间距（padding / margin / gap）**不许自己写数字**。

> 原因：官方 token 是 8 的倍数为主（4、12 补充），
> 自己写 15px、18px 这种值，页面之间就不统一了。

---

## R2. 颜色必须走语义层

token 分两层，**只准用语义层**：

| 层 | 例子 | 能不能用 |
|---|---|---|
| 语义层（basic 集合） | `--td-brand-color`、`--td-text-color-primary` | ✅ 只能用这个 |
| 底层色阶（color 集合） | `--td-brand-color-7`、`--td-gray-color-3` | ❌ 不许直接引用 |

原因：语义层会自动跟随 light/dark 模式，底层色阶不会。

**文本颜色对照表**

| 场景 | 用什么 |
|---|---|
| 标题、正文、数值 | `--td-text-color-primary` |
| 标签名、辅助说明 | `--td-text-color-secondary` |
| 输入框占位符 | `--td-text-color-placeholder` |
| 禁用态文字 | `--td-text-color-disabled` |
| 品牌色文字、链接按钮 | `--td-text-color-brand` |
| 深色/彩色底上的文字 | `--td-text-color-anti` |

**背景 / 按钮 / 边框对照表**

| 场景 | 用什么 |
|---|---|
| 页面背景 | `--td-bg-color-page` |
| 卡片 / 容器背景 | `--td-bg-color-container` |
| 卡片悬停 / 按下 | `--td-bg-color-container-hover` / `-active` |
| 次级容器（输入框底色等） | `--td-bg-color-secondarycontainer` |
| 主按钮背景 | `--td-brand-color` |
| 主按钮悬停 / 按下 | `--td-brand-color-hover` / `-active` |
| 主按钮禁用 | `--td-brand-color-disabled` |
| 次按钮 / 选中态浅底 | `--td-brand-color-light` |
| 危险按钮 | `--td-error-color` |
| 成功 / 警告 / 错误 提示 | `--td-success-color` / `--td-warning-color` / `--td-error-color` |
| 边框 / 分割线 | `--td-component-stroke` |
| 控件边框（输入框等） | `--td-component-border` |
| 弹窗遮罩 | `--td-mask-active` |

**完整版在 `tokens.json` 的 `semantic.$sceneMap`（27 条）。
先查这张表，找不到再自己判断。**

---

## R3. 组件必须用库里的

**禁止**用 div + CSS 手搓一个长得像 Button 的东西。

- 库里有的 → 直接用，并写清用的是哪个变体
- 库里没有 → **走 R5 流程**，不许手搓替代品

判断"有没有"看 `03-components/components.json` 的 `sets` 键。

**某个场景该用哪个组件，先查 `04-patterns/PATTERNS.md`。**
11 个模式每个都有「场景 → 组件」对照表：
底部操作栏（P2）· 信息展示行（P3）· 表单字段（P5）· 列表项（P6）·
状态标签（P7）· 弹出面板（P8）· 可选项列表（P9）· 页面状态（P10）· 交互（P11）。

找不到对应场景，再回来翻 `components.json`。

### 纯 HTML 原型里，组件表现为 `t-*` 类名

这是 R3 的落地方式，也是最容易糊弄的地方。**HTML 里必须用官方类名**，不能用自己起的名字。

```html
<!-- ❌ 禁止：自己起的名字，看着像但不是组件 -->
<div class="btn btn-primary">提交</div>
<div class="card">
  <div class="row"><span class="label">收款单位</span><span class="value">xxx</span></div>
</div>

<!-- ✅ 正确：官方类名 -->
<button class="t-button t-button--primary t-button--size-medium">
  <span class="t-button__content">提交</span>
</button>
<div class="t-cell-group">
  <div class="t-cell">
    <div class="t-cell__title"><span class="t-cell__title-text">收款单位</span></div>
    <div class="t-cell__note">xxx</div>
  </div>
</div>
```

**类名从哪来**：`03-components/classnames.json` 的 `allClasses`（303 个），从官方样式表逐组件提取。

**命名规则**：

| 类型 | 格式 | 例子 |
|---|---|---|
| 基础类 | `t-组件名` | `t-button`、`t-cell`、`t-tag` |
| 修饰符 | `t-组件名--变体` | `t-button--primary`、`t-tag--large` |
| 元素 | `t-组件名__元素` | `t-button__content`、`t-cell__title` |

**自查**：数一下产出代码里 `t-*` 类名的数量。**如果全是自己起的类名，说明整页都是手搓的，不合格。**

**注意**：业务布局容器（页面骨架、区块标题、底部操作栏）允许自建类名，因为它们不是 TDesign 组件。但要和 `t-*` 区分开，命名上不要用 `t-` 前缀。

---

## R4. 组件变体必须显式声明

每个组件用法必须写明变体，不许只说"用个 Button"。

```markdown
<!-- ✅ 正确 -->
Button 按钮 · variant=base, theme=primary, size=medium, shape=rectangle

<!-- ❌ 错误 -->
一个主要按钮
```

```vue
<!-- ✅ 正确 -->
<t-button theme="primary" size="medium">提交</t-button>

<!-- ❌ 错误 -->
<t-button>提交</t-button>
```

### ⚠️ Figma 变体名 ≠ Vue API 名

这是最容易出错的地方。**Figma 里的变体属性是设计侧命名，Vue 代码的 props 是另一套**，不能直接照搬。

| 组件 | Figma 变体属性 | Vue prop | 差异 |
|---|---|---|---|
| 全部 | `prefixIcon` / `suffixIcon` | `icon` / `suffix` 插槽 | Figma 是布尔，Vue 是插槽 |
| Button | `theme=text` | **无** | Vue 的 `theme` 只有 `default/primary/danger/light` |
| Button | `variant=ghost` | **无** | ghost 是独立布尔 prop：`:ghost="true"` |
| Button | `size=extraSmall` | `size="extra-small"` | 驼峰 → 连字符 |
| Button | `press=true` | **无** | 仅设计态的按下效果预览 |
| Input | `disable=true` | `disabled` | 少了 d |
| Input | `label=true` | `label` 插槽 | Figma 是布尔，Vue 用插槽 |
| Textarea | `lable=true` | `label` | Figma 里拼错了，Vue 是正确的 label |
| Textarea | `Indicator=true` | `indicator` | 首字母大小写 |

**处理原则**：

- 给 Figma 用的 → 照 Figma 变体名，见 `03-components/components.json`
- 给 Vue 用的 → 查 [官方 API 文档](https://tdesign.tencent.com/mobile-vue/components/button?tab=api)，**不要从 Figma 变体名反推**
- 拿不准的 prop → 查文档，不许猜

**必查的几个官方文档**：

| 组件 | 地址 |
|---|---|
| Button | `https://tdesign.tencent.com/mobile-vue/components/button?tab=api` |
| Input | `https://tdesign.tencent.com/mobile-vue/components/input?tab=api` |
| Textarea | `https://tdesign.tencent.com/mobile-vue/components/textarea?tab=api` |
| Cell | `https://tdesign.tencent.com/mobile-vue/components/cell?tab=api` |
| Tag | `https://tdesign.tencent.com/mobile-vue/components/tag?tab=api` |
| NavBar | `https://tdesign.tencent.com/mobile-vue/components/navbar?tab=api` |
| Steps | `https://tdesign.tencent.com/mobile-vue/components/steps?tab=api` |
| Dialog | `https://tdesign.tencent.com/mobile-vue/components/dialog?tab=api` |
| Toast | `https://tdesign.tencent.com/mobile-vue/components/toast?tab=api` |

---

## R4b. Vue 技术栈说明

**TDesign Vue Next 和 Element Plus 是两个完全独立的产品，没有任何从属关系。**

| 项 | TDesign Vue Next | Element Plus |
|---|---|---|
| 出品方 | 腾讯 | 饿了么 |
| 组件前缀 | `<t-*>` | `<el-*>` |
| 设计语言 | TDesign | Element Design |
| 仓库 | `Tencent/tdesign-vue-next` | `element-plus/element-plus` |

**不要**说"Element Plus 风格的 TDesign"——没这种东西。两者的视觉和 API 都不同。

### 本项目用哪个包

TDesign 有多个 Vue 包，**移动端必须用 mobile 版**：

| 包名 | 用途 | 本工具包是否适用 |
|---|---|---|
| `tdesign-mobile-vue` | **移动端**（375 宽） | ✅ **用这个** |
| `tdesign-vue-next` | 桌面端 | ❌ 组件尺寸和布局都不对 |

```bash
npm i tdesign-mobile-vue
```

```js
// main.js
import TDesign from 'tdesign-mobile-vue';
import 'tdesign-mobile-vue/es/style/index.css';

app.use(TDesign);
```

> 注：早期 TDesign 的移动端 Vue 版本包含在 `tdesign-vue-next` 里，后拆分为独立包 `tdesign-mobile-vue`。本工具包基于 Figma 的 **TDesign for mobile** 文件，对应 `tdesign-mobile-vue`。

---


## R5. 缺组件 → 标记 + 阻塞（核心规则）

发现组件库没有你要的东西时，**按这个顺序做，不许跳步**：

### 第 1 步：先确认真的没有

查 `03-components/components.json`，再用下面三种组合方式试着拼：

1. **组件拼装** —— 用现有组件嵌套能不能实现？
   例：附件列表 = `Upload` + `Cell`
2. **变体组合** —— 是不是某个变体的某个参数没试到？
   例：`Tag` 有 `closable=true` 变体，不需要自己画关闭按钮
3. **布局替代** —— 换个信息组织方式能不能不用它？
   例：没有"横向时间轴"，改用 `Steps layout=vertical`

**只有三种都试过还不行，才算缺口。**

**特例：图表** —— 图表不在 `components.json` 里，但 TDesign 体系有 **TVision** 图表组件库。
要图表先看 `03-components/TVISION.md`，不要当缺口处理，也不要用 div 硬画。

### 第 2 步：产出代码里的标记

```html
<!-- 🚧 GAP-001 开始：大字号金额输入（组件库无） -->
<div class="td-gap" data-gap="GAP-001">
  <span class="td-gap__label">🚧 待 UI 补设计</span>
  <div class="td-gap__placeholder">大字号金额输入</div>
</div>
<!-- 🚧 GAP-001 结束 -->
```

```vue
<!-- 🚧 GAP-001 开始：大字号金额输入（组件库无） -->
<div class="td-gap" data-gap="GAP-001">
  <span class="td-gap__label">🚧 待 UI 补设计</span>
  <div class="td-gap__placeholder">大字号金额输入</div>
</div>
<!-- 🚧 GAP-001 结束 -->
```

配套样式（每个项目复制一次，不许改）：

```css
.td-gap {
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  gap: var(--td-comp-margin-xs);
  min-height: 88px;
  padding: var(--td-comp-paddingTB-l) var(--td-comp-paddingLR-l);
  background: repeating-linear-gradient(
    45deg,
    rgba(237, 123, 47, 0.04),
    rgba(237, 123, 47, 0.04) 8px,
    transparent 8px,
    transparent 16px
  );
  border: 1px dashed var(--td-warning-color);
  border-radius: var(--td-radius-medium);
}
.td-gap__label {
  font-size: var(--td-font-size-body-small);
  color: var(--td-warning-color);
  font-weight: 600;
}
.td-gap__placeholder {
  font-size: var(--td-font-size-body-small);
  color: var(--td-text-color-placeholder);
  text-align: center;
}
```

### 第 3 步：写进 UI-REQUEST.md

在页面输出目录建 `UI-REQUEST.md`，一个缺口一条，模板见 `05-gaps/GAPS.md`。

### 第 4 步：在最终回复里点名

产出完成后，回复里必须有这一段：

```markdown
## 🚧 需要 UI 协助（1 项）

| 编号 | 位置 | 缺什么 | 影响 |
|---|---|---|---|
| GAP-001 | 金额区 | 大字号金额输入 | 该区域当前是占位块，无法交互 |

补齐后需重新生成本页面。
```

**不许**：不说、轻描淡写、或者自己画个差不多的糊上去。

---

## R6. 禁止的"糊弄"行为

以下行为一律算违规：

| 行为 | 为什么不行 |
|---|---|
| 用 `<input type="date">` 冒充日期选择器 | 浏览器原生控件，与 TDesign 视觉完全不兼容 |
| 用 `Select` 冒充"多选 + 搜索 + 分组" | 交互能力差太远，用户会以为是 bug |
| 用 `Cell` 拼表单字段行 | TDesign Mobile 的 Cell 没有右侧 value 位，必须用 `Input` |
| 自己画 SVG 图标 | 库里有 2362 个图标名，没有的就标缺口（详见 `03-components/ICONS.md`） |
| 用 emoji 当图标 | 同上 |
| 猜图标名（`icon-plus`、`icon_delete`） | 图标名没有统一前缀，猜必错。查 `ICONS.md` 第四节 |
| "简化"设计：把两栏砍成一栏、把图表换成数字 | 这是改需求，不是实现需求 |
| **用 div 硬画图表** | 图表有 TVision（腾讯官方图表库，继承 TDesign）。见 `03-components/TVISION.md`、`05-gaps/GAPS.md` GAP-007 |
| **删掉"放不下"的字段** | 字段是需求，布局是实现。放不下就换布局，不能删需求（见 R0） |
| **列表卡片塞满全部字段** | 12 列全放卡片上 = 把表格竖过来，比表格还难看。卡片只放 3~5 个，其余进详情（见 R0 列表页专项） |
| **加"应该有"的字段** | 屏幕放得下不代表性该有。源材料里没有就是没有（见 R0） |
| **改字段名让它更通顺** | 术语统一是产品决策，不是 AI 的职责（见 R0） |
| 写 `TODO` 代替实现 | 要么实现，要么标 🚧 |
| **反复读图不动手** | 读图是手段不是成果。只读一遍，然后必须产出（见 R0） |
| **列完清单就停等确认** | 清单是自己核对用的，不是交付物。要和页面一起给 |

### 图标专项要求（R6 补充）

图标是最容易做错的地方，单独说明：

1. **只能用库里的名字**，查 `03-components/ICONS.md` 第四节「业务场景速查」
2. **不许自绘 SVG**，不许用 emoji（🚀 ⚡ 📄），不许用 Unicode 符号（▢ ◎ ▤）
3. **尺寸在代码里用 `size` 属性控制** —— 图标在 Figma 里都是 16×16，但代码里可以任意放大，矢量不糊
4. **文件类型图标按扩展名映射**，对照表见 `ICONS.md` 或 `components.json` 的 `icons.fileTypeMap`
5. **同一页面内线条版和填充版不混用**
6. 找不到图标时：换同义词搜 → 查分类 → 还是没有就标 🚧
7. **按需查，别预读** —— `ALL-ICONS.json` 有 5 万字符
   - 先看 `ICONS.md` 第四节「业务场景速查」（常用场景这里有答案）
   - 查不到再去 `ALL-ICONS.json` 按名字搜
   - **页面不需要图标时，这一轮就别读它**

---

## R7. 移动端硬性规格

| 项 | 要求 |
|---|---|
| 设计基准 | 375px（**排版基准，不是画布宽度**） |
| 页面宽度 | `100%`，跟着浏览器窗口走，不写死 375px |
| 触控区域 | 任何可点击元素 **≥ 44×44px** |
| 正文字号 | ≥ 12px（`--td-font-size-body-small`） |
| 底部固定栏 | `padding-bottom: calc(12px + env(safe-area-inset-bottom))` |
| 滚动容器 | `overscroll-behavior-y: contain` |
| 禁止 | `scrollIntoView`（会破坏父级滚动） |
| 禁止 | hover 作为唯一反馈（微信内置浏览器没有 hover） |
| 禁止 | 固定宽高手机壳（见 R9 HTML 原型要求） |

**「375px 基准」是什么意思**：按 375px 宽度设计排版节奏（每行几个字段、间距多少），
但实际渲染时容器宽度用 `100%`。用户在宽屏看会自然撑开，在手机上就是 375px 左右。

---

## R8. 中文排版

- 行高：正文 1.7–1.9，标题 1.25–1.4
- 中英文、中文与数字之间留空格：`使用 Vue 构建`、`共 128 条`
- 标点全角：，。：「」
- **中文不用斜体**（没有真斜体），要强调用字重或颜色
- 段落不首行缩进

---

## R9. 产出结构

```
output/<页面名>/
├── index.html           # 可交互原型（单文件，无外部依赖）
├── vue/
│   ├── <PageName>.vue   # 页面主文件
│   └── README.md        # 依赖的 TDesign 组件和版本
├── FIELDS.md            # 字段清单（R0 用，见下）
└── UI-REQUEST.md        # 缺口清单（没有缺口也要写：无）
```

**源材料是列表页时**，多产出两个页面（可以放在同一个 index.html 里）：
- 列表页（卡片只放 3~5 个关键字段，带「查看全部」入口）
- 详情页（全部字段展开）

```html
<!-- index.html 里两个页面状态，用 hash 或 data-page 切换 -->
<div data-page="list">...卡片...</div>
<div data-page="detail">...完整字段...</div>
```

### FIELDS.md 格式

每做一个页面，都要产出这份清单，作为字段完整性的凭证。

```markdown
# 字段清单

源材料：付款单列表页截图
总数字段：12

| # | 字段名 | 位置 | 控件 | 备注 |
|---|---|---|---|---|
| 1 | 所属框架项目 | 基本信息 | Input | |
| 2 | 项目名称 | 基本信息 | Input | |
| 3 | 项目属性 | 基本信息 | Select | |
| 4 | ❓电压等级 | 基本信息 | Select | 截图模糊，待确认 |
```

**这份清单必须和最终页面字段数一致。** 不一致就是没做完。

### HTML 原型要求

- 单文件，不引 CDN（微信内打开要能跑）
- 必须实现：默认态、空态、加载态、错误态、禁用态
- 主流程能点通
- **不要套手机壳**（不加 375×812 的外框、不加刘海、不加圆角边框）
- 页面本身就是 100% 宽、`100dvh` 高，跟着浏览器窗口走

**为什么不套框**：用户自己把浏览器窗口拖到手机宽度就能看效果。
外面再套一个 375px 的手机壳，反而要拖到 9 层窗口才够，白占地方。

```css
/* ❌ 禁止 —— 套壳 */
.phone-frame {
  width: 375px; height: 812px;
  border-radius: 40px; border: 12px solid #000;
  margin: 40px auto;
}

/* ✅ 正确 —— 直接铺满视口 */
body {
  margin: 0;
  min-height: 100dvh;
  background: var(--td-bg-color-page);
}
```

**唯一例外**：页面里有明显的横向溢出需要限制时，可以加 `max-width: 100vw; overflow-x: hidden;`，
但仍然**不许**加固定宽高的外框。

### 标准骨架（照抄这个）

```html
<!DOCTYPE html>
<html lang="zh-CN">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1,viewport-fit=cover">
<title>页面标题</title>
<style>
  html, body { margin: 0; padding: 0; }
  body {
    width: 100%;
    min-height: 100dvh;
    background: var(--td-bg-color-page);
    font-family: -apple-system, "PingFang SC", sans-serif;
    color: var(--td-text-color-primary);
  }
  .page-footer {
    position: sticky;
    bottom: 0;
    padding: 12px 16px calc(12px + env(safe-area-inset-bottom));
    background: var(--td-bg-color-container);
  }
</style>
</head>
<body>
  <!-- 内容直接放这里，不要包一层 .phone / .frame / .device -->
</body>
</html>
```

### Vue 要求

- 用 **`tdesign-mobile-vue`**（TDesign 官方移动端 Vue 组件库）：`<t-button>`、`<t-input>`、`<t-cell>` 等
- prop 必须查官方 API 文档确认，**不许从 Figma 变体名反推**（见 R4 的对照表）
- 样式一律用 TDesign 的 CSS 变量，不写死色值
- 必须能直接 `npm i tdesign-mobile-vue` 后跑起来
- **不要**混入 Element Plus 的任何东西（`<el-*>` 标签、`el-` 类名、Element 的色板）

```vue
<!-- ✅ 正确 -->
<script setup>
import { ref } from 'vue';
const amount = ref('');
const canSubmit = ref(false);
</script>

<template>
  <t-navbar title="支付申请" left-arrow />
  <t-cell-group>
    <t-input label="收款单位" placeholder="请选择" />
  </t-cell-group>
  <t-button theme="primary" block :disabled="!canSubmit">提交</t-button>
</template>

<style scoped>
.page {
  min-height: 100dvh;
  background: var(--td-bg-color-page);
  padding-bottom: calc(16px + env(safe-area-inset-bottom));
}
</style>
```

---

## R10. 交付前自检

产出前逐条过：

**内容完整性（最重要，先查这个）**
- [ ] 回复里没有大段描述截图内容（只留结论）
- [ ] **先把图转成了文字清单，之后的代码是照着清单写的**
- [ ] 写代码过程中没有回头再看图
- [ ] 字段清单和页面在同一次回复里给出，没有分轮
- [ ] 源材料字段数 = 页面字段数（数一遍，不相等不许交）
- [ ] 如果是列表页：卡片字段数 ≤ 5，且有「查看全部」入口
- [ ] 如果是列表页：详情页也产出，字段全在
- [ ] 字段名和源材料一字不差（没有增字、删字、换词）
- [ ] 没有源材料里不存在的字段
- [ ] 看不清的字段有标注提问，不是猜的

**设计规范**
- [ ] 所有颜色都来自 `tokens.json` 的语义层，没有硬编码色值
- [ ] 所有字号、圆角都来自 token
- [ ] 所有可点击元素 ≥ 44×44px
- [ ] 每个组件都写明了变体
- [ ] 缺口全部标了 🚧，并写进 `UI-REQUEST.md`
- [ ] 最终回复里有"需要 UI 协助"章节
- [ ] 中文排版符合 R8
- [ ] 没有 `scrollIntoView`
- [ ] 没有 emoji 当图标
- [ ] HTML 能离线打开，不依赖任何 CDN
- [ ] **没有套手机壳**（无固定 375×812 外框、无刘海、无模拟边框）
- [ ] 页面宽度用 `100%`，跟着浏览器窗口走
