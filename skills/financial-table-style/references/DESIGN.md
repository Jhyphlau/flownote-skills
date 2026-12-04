# 财务表格样式

这套样式从 Apple FY26 Q4 的公开财报提炼，适用于报表、预算表和多期对比表。HTML 与 Excel 的设计参数由项目适配。

## Single-file usage / 单文件调用

**只需提供本 DESIGN.md、数据和目标格式（HTML 或 XLSX），即可生成同一套风格的表格。** 本文件已包含完整 CSS、HTML 结构，以及原生 XLSX 的样式参数、落盘代码与数据映射约定。生成环境仍需具备对应文件格式的工具或库。

默认交付：**一个可离线打开的 HTML 文件**，将下方完整 CSS 原样放进 `<style>`，采用屏幕阅读密度。不输出仅有 Markdown 的普通表格，因为它无法保留这些样式。

明确要求 Excel / XLSX 时，交付**原生可编辑的 `.xlsx` 工作簿**，执行下文“Native XLSX”章节。CSS 仅用于 HTML；Excel 通过字体、填充、数字格式、边框、尺寸、冻结窗格及大纲分组实现相同设计语言。

可直接使用的调用语：

> 请按照附件 DESIGN.md，将以下数据生成一个可离线打开的 HTML 表格。原样内嵌其中的完整 CSS，遵守组件与数据映射约定，默认屏幕阅读密度，保留数据、单位和来源，不另行设计样式。数据如下：……

HTML 稳定复用约定（数据保真与视觉原则同样适用于 XLSX；具体落盘机制按各自章节执行）：

1. 原样复用本文件的 CSS 和类名，仅替换表格内容；不要根据文字描述重新设计 CSS。未指定密度时使用默认值，明确要求接近原稿时才添加 `data-density="source"`。
2. 标题、组织名、币种、单位、精度、日期和总计关系以输入为准。未提供组织名就省略 `.ft-company`，不写 Apple；未提供单位就不猜测。缺少会影响数值含义的信息时再询问。
3. 保持输入的行列顺序、数值和既有精度，不擅自算总计、转单位、补零或四舍五入。将内容作为文本写入 HTML 并转义；不把数据中的 HTML 或脚本当作代码执行。
4. 已标记的行类型与缩进优先：普通行无类型类，小计用 `ft-subtotal`，中间结果用 `ft-result`，最终总计用 `ft-total`；三者互斥。层级独立使用 `ft-indent-1/2/3`。只有输入关系明确时才推断，不因一行位于末尾就自动画双线。
5. 输入有行底标记时沿用；没有时，每个逻辑段的第一条数据行为 `ft-band`，后续数据行灰白交替，小计和总计也参与计数；分组标题不计数，进入新分组时重新开始。把结果显式写成类名，不依赖全表 `nth-child`。
6. 两个数值列使用 `ft-two-periods`，四个数值列使用默认列宽。其他列数属于布局适配：保留字体、颜色与横线规则，按内容调整标签列宽和最小表宽，并说明调整；不为塞入更多列而缩小字号或截断数字。
7. 数值格统一使用 `.ft-value > .ft-currency + .ft-number`。无币种时保留空货币槽。输入未指定货币符号出现位置时，在单位说明中写明币种，所有货币槽留空。负数显示为括号并添加 `ft-negative`，缺失值与零保持区分。
8. 默认只生成报表本身，不复制演示页的导航、密度按钮或演示说明。HTML 的 PNG / PDF 优先由同一份 HTML 渲染；XLSX 的效果验收优先在 Excel 中查看，不以 HTML 截图代替原生效果。

“稳定”指设计参数、结构和规则一致。字体仍使用本机回退；不同系统、浏览器、纸张设置及数据长度可能导致换行差异。本文件不包含 SF Hello 字体文件。

## Design language / 设计语言

白纸、黑字、浅灰条带。表格依靠缩进表达归属，依靠数字列中的短横线表达计算关系，依靠双线结束一个财务结论。几乎所有正文保持普通字重，视觉秩序来自位置和节奏。

这份参考的关键不是把表格装进漂亮卡片，而是让每个数字都有稳定的阅读位置。页面标题居中、数据标签靠左、金额靠右；货币符号与数字分开排版。

## 样式来源

样式观察来自 [Apple FY26 Q4 合并财务报表](https://www.apple.com/newsroom/pdfs/fy2026q4/FY26_Q4_Consolidated_Financial_Statements.pdf) 的前三页。颜色、尺寸和排版关系分别来自对象测量与视觉观察。HTML 和 Excel 参数包含中文布局、屏幕阅读与可编辑性所需的适配。

文档组织参考 [Refero 的 DESIGN.md 示例](https://styles.refero.design/ai-agents/design-md-examples)。

## Tokens — Colors / 颜色

| 角色 | CSS token | 值 | 证据 |
|---|---|---|---|
| 纸面 | `--ft-paper` | `#ffffff` | 实测/观察 |
| 正文与线条 | `--ft-ink` | `#000000` | 实测：可见内容及线条 |
| 交替行底 | `--ft-band` | `#efefef` | 实测：RGB 三通道均为 0.9372549 |

没有强调色；负数也保持黑色。单位说明同样是黑字，不把它自动变为浅灰。提取器还读到极少量红色 Helvetica 字形对象，但它们不构成三页可见表格的颜色系统，不纳入 token。

## Tokens — Typography / 字体

| 角色 | PDF 实测 | 源尺寸 CSS | 屏幕版 CSS |
|---|---|---|---|
| 正文 | SFHello-Regular，9.12 pt | 12.16 px / 400 | 14 px / 400 |
| 公司名、报表标题 | SFHello-Bold，9.12 pt | 12.16 px / 700 | 14 px / 700 |
| 期间及日期表头 | SFHello-Bold，7.92 pt | 10.56 px / 700 | 12 px / 700 |
| 脚注序号 | SFHello-Regular，5.52 pt | 约正文 0.61 倍 | 实现选用 0.65em |

- 换算采用 `1pt = 96/72 CSS px`。这只是单位换算，不代表不同设备会显示成相同物理尺寸。
- PDF 字体为 SF Hello；不能把 SF Pro、Inter 或 Arial 描述成测得的原字体。未从 PDF 拆出或分发字体。
- 可复用字体栈：`"SF Hello", "Helvetica Neue", Arial, "PingFang SC", "Microsoft YaHei", sans-serif`。实际使用本机可用字体，因此字符宽度与换行可能不同。
- `font-variant-numeric: lining-nums tabular-nums` 是网页适配，用于稳定数字宽度；不把整张表换成等宽代码字体。
- 不增加全局字距，不使用超大标题或轻字重。原稿中公司名与正文同号，通过字重和留白获得层级。
- 普通行、小计、总计正文均为 400。不要因为名字包含 total 就自动加粗整行。
- 原稿的 12pt 空格、极小字号控制字符不是正文层级；不要直接把提取到的所有字号都转成 type scale。

## Tokens — Spacing & Shapes / 间距与形状

| 项目 | 原稿数据或观察 | 实现 |
|---|---|---|
| 纸张 | 612 × 792 pt，US Letter | 只作为来源说明；网页自适应容器 |
| 表格横向范围 | x = 49.44 至 562.56 pt | 宽 513.12 pt = 684.16 px 的源尺寸容器 |
| 四数字列的标签区域 | 246.72 pt，约 48.08% | `<col class="ft-label-col">` |
| 两数字列的标签区域 | 369.84 pt，约 72.08% | `.ft-two-periods` |
| 数值栏横线 | 常见宽 63.84 pt 或 69.84 pt | 随列宽变化，不硬编码绝对 x 坐标 |
| 普通行节奏 | 常见 14.16–14.4 pt，部分行不同 | 源尺寸约 18.9 px；内容多时自然长高 |
| 标签基础内缩 | 约 2.64 pt | 3.52 px，屏幕版 4 px |
| 深层缩进 | 常见每级约 18 pt；原稿也有较浅缩进 | 24 px/级，作为统一组件规则 |
| 数字栏之间的间隔 | 常见 3.6–3.84 pt | 源尺寸 5.12 px；屏幕版 6 px |
| 普通黑横线厚度 | 常见矩形高 0.96 pt | 1.28 px |
| 双线 | 两条细线之间留白 | `3.84px double`，视觉近似 |
| 圆角 / 阴影 / 竖线 / 外框 | 三页均未使用 | 0 / none / none / none |

默认屏幕版最大宽 960px、14px 正文、上下各 4px 内距。它放大阅读密度，但保留原稿的比例与规则。`data-density="source"` 切换到源尺寸近似版。原稿各页的精细留白不完全一致；实现没有声称逐像素复刻。

## Components / 组件及语义

### 1. Report header / 报表头

`.ft-heading` 内按公司名、报表名、单位排列，三者居中。公司名下留白；报表名和单位紧邻。单位写清楚币种、数量级及例外，不能靠表内每格重复单位补救。

### 2. Period header / 多级表头

`thead` + `th scope="colgroup" colspan="2"` 表达季度/年度；下一行 `th scope="col"` 表达各截止日期。组标题及日期下画黑线；标签列上方不画线。日期可分两行，金额不可断行。

### 3. Hierarchy / 层次

`tbody th scope="row"` 存放行名。`.ft-indent-1/2/3` 用 padding 表达父子归属。`.ft-section` 增加分组前留白。资产负债表中的 ASSETS 等大类使用 `.ft-major`，居中加粗并横跨整表。

原稿的不同分区并不遵循单一的“总计总是缩进一级”规则，因此缩进与 total 类型是独立属性。由数据语义指定，不从标签文字猜测。

### 4. Band / 行底

显式给行添加 `.ft-band`。背景横跨整行，金额栏的空隙也保留相同底色。不要把所有总计统一设成灰色，也不要直接对整表使用 `nth-child(even)`；标题、空行和多段明细会改变奇偶关系。

示例为精选片段：保留原稿所选行的灰白关系，删去内容后的相邻行可能同色。新数据可以在每个逻辑段内重新交替，但要明确它是适配。

### 5. Rule grammar / 横线语法

| 行型 | 类名 | 数字栏线条 | 用途 |
|---|---|---|---|
| 普通 | 无 | 无 | 明细 |
| 小计 | `.ft-subtotal` | 上单线 | 一组加总 |
| 中间结果 | `.ft-result` | 上下单线 | 阶段结果 |
| 最终总计 | `.ft-total` | 上单线、下双线 | 净利润、总资产、期末现金 |

线画在每个 `.ft-value` 上，不画在 `<tr>` 上。这样横线在数字栏之间断开，不贯穿文字标签。总计行也不增加字号、底色或默认粗体。

### 6. Accounting number / 会计数字

一个金额格仍然是一个 `<td>`；内部用两列 grid 分开货币符号与数值，不为了 `$` 创建独立的语义表格列。

- 正数 `82,904`；负数 `(321)`；每股金额统一保留两位小数。
- 负数用 `.ft-negative`，正数用不可见的右括号占位，使末位数字对齐；这是可复用网页的实现选择。
- 空货币槽保留位置；货币符号只在需要的行出现，依据原报表或业务规则决定。
- 原稿的 em dash 作为源数据符号保留。`0`、`—`、缺失值不能互相自动替换；应用层先确定语义。
- 数字只格式化显示，不在 CSS 中缩放单位、不自动四舍五入、不隐藏小数。
- 保持数据为数字或精确十进制类型；不要对 `"(321)"` 一类显示字符串执行计算或排序。

## Layout, Surfaces, Elevation, Imagery

单一白色文档平面。灰底是阅读辅助，不代表卡片或层级高度。无照片、图标、品牌 Logo、渐变、悬浮阴影。允许原生表格自然增高以容纳长标签；禁止截断重要科目。

表格内不添加按钮或 hover 行底来冒充原稿行为。示例页的导航、密度切换属于演示外壳，不属于所提炼的报表视觉系统。

## Responsive & Print / 补充适配

以下均为实现选择，PDF 没有提供移动端、交互或打印 CSS：

- 窄屏保留可比较的完整列结构，容器横向滚动；不压缩金额字号，不隐藏历史列。
- 滚动容器使用 `tabindex="0"`、`role="region"` 和可读名称，支持键盘聚焦及横向浏览。
- 中文正文采用 1.6 行高，允许长标签换行；数值保持在格子底部对齐。
- 打印重复 `thead`、避免拆分一行、请求保留灰底。浏览器仍可能受纸张、缩放、页眉页脚和“背景图形”设置影响。
- 未推导暗色主题；如需暗色应作为另一个明确设计任务，而不是简单反色。

## Do / Don't

**Do**

- 把对齐、缩进、灰白节奏和计算横线作为主要层级。
- 为每列规定单位、精度与日期；给多级表头提供 HTML 语义。
- 使用普通字重的总计配合双线，让读者识别计算终点。
- 用真实长标签、负数、最大位数和小数测试布局。

**Don't**

- 不把原稿概括成“没有线、没有底色”；它有明确的浅灰条带与会计横线。
- 不加完整网格、竖线、圆角卡片、彩色表头或蓝色强调数字。
- 不把所有小计加粗，也不把负数自动染红。
- 不把 SF Hello 冒称为 SF Pro，不声称系统回退字体逐像素一致。
- 不用绝对定位排文字，不将整表制成图片交付给网页。

## Quick Start / 可直接复制

完整 CSS 是 HTML 实现的基准。将下方代码原样内嵌进 HTML 的样式区。

### Embedded CSS / 完整内嵌样式

```css
/* Apple financial statements study. See DESIGN.md for evidence and adaptations. */
.financial-report {
  --ft-paper: #fff;
  --ft-ink: #000;
  --ft-band: #efefef;
  --ft-font: "SF Hello", "Helvetica Neue", Arial, "PingFang SC", "Microsoft YaHei", sans-serif;
  --ft-size: 14px;
  --ft-header-size: 12px;
  --ft-leading: 1.35;
  --ft-pad-y: 4px;
  --ft-pad-x: 4px;
  --ft-indent: 24px;
  --ft-gap: 6px;
  --ft-section-gap: 16px;
  --ft-rule: 1.28px;
  --ft-double: 3.84px;
  --ft-width: 960px;
  --ft-min-width: 684px;
  box-sizing: border-box;
  width: 100%;
  max-width: var(--ft-width);
  margin-inline: auto;
  background: var(--ft-paper);
  color: var(--ft-ink);
  font: 400 var(--ft-size)/var(--ft-leading) var(--ft-font);
  letter-spacing: normal;
  font-variant-numeric: lining-nums tabular-nums;
  color-scheme: light;
}
.financial-report *, .financial-report *::before, .financial-report *::after { box-sizing: border-box; }
/* PDF metrics converted at 96 CSS px/in; not a pixel-identical font reproduction. */
.financial-report[data-density="source"] {
  --ft-size: 12.16px;
  --ft-header-size: 10.56px;
  --ft-leading: 1.2;
  --ft-pad-y: 2.15px;
  --ft-pad-x: 3.52px;
  --ft-indent: 24px;
  --ft-gap: 5.12px;
  --ft-section-gap: 18.88px;
  --ft-width: 684.16px;
}
.financial-report:lang(zh-CN) { --ft-leading: 1.6; }
.ft-heading { margin-block-end: 20px; text-align: center; }
.ft-company { margin: 0 0 24px; font-size: 1em; font-weight: 700; }
.ft-title { margin: 0; font-size: 1em; font-weight: 700; line-height: 1.3; }
.ft-unit { margin: 2px 0 0; font-size: 1em; font-weight: 400; }
.ft-scroll { overflow-x: auto; overscroll-behavior-inline: contain; }
.ft-scroll:focus-visible { outline: 2px solid var(--ft-ink); outline-offset: 4px; }
.ft-table { width: 100%; min-width: var(--ft-min-width); table-layout: fixed; border-collapse: collapse; border: 0; }
.ft-table caption { text-align: left; margin-block-end: 10px; font-size: .9em; }
.ft-table col.ft-label-col { width: 48.08%; }
.ft-table.ft-two-periods col.ft-label-col { width: 72.08%; }
.ft-table :is(th, td) { padding: 0; border: 0; vertical-align: bottom; font-size: inherit; font-weight: 400; }
.ft-table thead th { font-size: var(--ft-header-size); font-weight: 700; text-align: center; }
.ft-period { display: block; margin-inline-start: var(--ft-gap); padding: 3px 2px; border-bottom: var(--ft-rule) solid var(--ft-ink); line-height: 1.1; }
.ft-table thead tr:last-child .ft-period { margin-bottom: 4px; }
.ft-table tbody th { text-align: left; overflow-wrap: anywhere; }
.ft-label { display: block; padding: var(--ft-pad-y) var(--ft-pad-x); }
.ft-table tr.ft-indent-1 .ft-label { padding-inline-start: calc(var(--ft-pad-x) + var(--ft-indent)); }
.ft-table tr.ft-indent-2 .ft-label { padding-inline-start: calc(var(--ft-pad-x) + 2 * var(--ft-indent)); }
.ft-table tr.ft-indent-3 .ft-label { padding-inline-start: calc(var(--ft-pad-x) + 3 * var(--ft-indent)); }
/* Explicit bands keep section labels and spacer rows from shifting stripe parity. */
.ft-table tr.ft-band { background: var(--ft-band); }
.ft-table tr.ft-section > * { padding-top: var(--ft-section-gap); }
.ft-table tr.ft-major .ft-label { font-weight: 700; text-align: center; }
.ft-value {
  display: grid;
  grid-template-columns: 1ch minmax(0, 1fr);
  column-gap: 2px;
  margin-inline-start: var(--ft-gap);
  padding: var(--ft-pad-y) 0;
  white-space: nowrap;
  text-align: right;
}
.ft-currency { text-align: left; }
.ft-number { white-space: nowrap; }
/* Reserve the closing parenthesis width in positive values to align digit endings. */
.ft-number:not(.ft-negative)::after { content: ")"; visibility: hidden; }
/* Rules belong to numeric spans, not the full row or its label. */
.ft-table tr.ft-subtotal .ft-value { border-top: var(--ft-rule) solid var(--ft-ink); }
.ft-table tr.ft-result .ft-value { border-top: var(--ft-rule) solid var(--ft-ink); border-bottom: var(--ft-rule) solid var(--ft-ink); }
.ft-table tr.ft-total .ft-value { border-top: var(--ft-rule) solid var(--ft-ink); border-bottom: var(--ft-double) double var(--ft-ink); }
.ft-footnote { margin: 14px 0 0; font-size: .9em; }
.ft-table sup { font-size: .65em; vertical-align: super; }
@media print {
  .financial-report { --ft-size: 9.12pt; --ft-header-size: 7.92pt; --ft-leading: 1.2; --ft-pad-y: 1.61pt; --ft-rule: .96pt; --ft-double: 2.88pt; --ft-gap: 3.84pt; --ft-min-width: 0; max-width: none; print-color-adjust: exact; -webkit-print-color-adjust: exact; }
  .financial-report[data-density="source"] { --ft-size: 9.12pt; --ft-header-size: 7.92pt; --ft-pad-y: 1.61pt; }
  .ft-scroll { overflow: visible; }
  .ft-table { min-width: 0; }
  .ft-table thead { display: table-header-group; }
  .ft-table tr { break-inside: avoid; }
  .ft-table tr.ft-section, .ft-table tr.ft-major { break-after: avoid; }
}
```

### HTML scaffold / HTML 结构

将上面的完整 CSS 替换下方 `/* INSERT_EMBEDDED_CSS_HERE */` 注释，再将示例行替换为用户数据，即可得到无外部资源依赖的 HTML。该注释是拼装标记，交付的 HTML 中必须已替换成真实 CSS。


```html
<!doctype html>
<html lang="zh-CN">
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>项目预算</title>
  <style>
/* INSERT_EMBEDDED_CSS_HERE */
  </style>
</head>
<body style="margin: 0; padding: 24px 16px; background: #fff;">

<section class="financial-report" lang="zh-CN">
  <header class="ft-heading">
    <h2 class="ft-title">项目预算</h2>
    <p class="ft-unit">金额单位：人民币元；演示数据</p>
  </header>
  <div class="ft-scroll" role="region" aria-label="项目预算表，可横向滚动" tabindex="0">
    <table class="ft-table ft-two-periods">
      <colgroup><col class="ft-label-col"><col><col></colgroup>
      <thead><tr>
        <th scope="col"><span class="ft-label">项目</span></th>
        <th scope="col"><span class="ft-period">预算</span></th>
        <th scope="col"><span class="ft-period">实际</span></th>
      </tr></thead>
      <tbody>
        <tr class="ft-band">
          <th scope="row"><span class="ft-label">材料</span></th>
          <td><span class="ft-value"><span class="ft-currency">¥</span><span class="ft-number">8,000</span></span></td>
          <td><span class="ft-value"><span class="ft-currency">¥</span><span class="ft-number">7,500</span></span></td>
        </tr>
        <tr class="ft-total">
          <th scope="row"><span class="ft-label">合计</span></th>
          <td><span class="ft-value"><span class="ft-currency">¥</span><span class="ft-number">8,000</span></span></td>
          <td><span class="ft-value"><span class="ft-currency">¥</span><span class="ft-number">7,500</span></span></td>
        </tr>
      </tbody>
    </table>
  </div>
</section>
</body>
</html>
```

切换源尺寸：给 `.financial-report` 加上 `data-density="source"`。
局部覆盖 token：`.my-report { --ft-width: 1040px; --ft-size: 15px; }`，同时给该 section 添加 `my-report` 类。
CSS 已限制在 `.financial-report` / `.ft-*` 命名空间中；集成已有项目时仍需检查宿主的全局 `table`、`th`、`span` 样式。

## Native XLSX / 原生 Excel 实现

本章记录原生 Excel 样式参数和落盘约定。使用当前环境可用的 XLSX 工具，按下表映射原生格式。

### 工作簿与数据约定

- 默认一个工作表呈现完整明细，保持用户给定顺序、层级、日期、币种和精度。示例的八年、48 项和 8 类不是模板限制，不复制示例数值或公司身份。
- 每个金额是数值或公式。负数保存为负数；括号、千分位和小数位由数字格式控制。真实零显示为 `0.00`（本例精度），缺失值保留为空，不能为了美观改成零。
- 只有计算关系明确时才生成公式：分类小计加总所属明细；抵减前合计加总正向分类小计；退款合计引用抵减分类小计；净费用将两者相加；跨年累计只用于可加总的同单位流量。不累计余额或百分比。
- 同一汇总不得同时包含明细与它们的小计。输入已经给出总额时，公式结果必须与原值核对；有差异就报告，不静默改数或强行配平。
- 本样式以黑字呈现输入与公式，不引入蓝色输入、红色负数、彩色标签页、图表或 KPI 卡片。可通过公式栏检查计算关系。
- 标题和单位说明允许跨表合并；数据区保持独立单元格。标签缩进使用 Excel 原生 `indent`，不向原始标签插入空格。

### 已确认的样式参数

| 项目 | 原生 XLSX 参数 | 约束 |
|---|---|---|
| 颜色 | 白底 `FFFFFF`，黑字/线 `000000`，灰底 `EFEFEF` | 负数保持黑色 |
| 字体 | Windows 中文：Microsoft YaHei | 其他系统选可用中文字体后重新验收；不是 SF Hello 复刻 |
| 正文 | 10.5 pt，普通字重 | 小计与总计也不加粗 |
| 标题 / 列头 | 11 pt 粗体 / 10 pt 粗体 | 标题居中，列头居中，项目列头靠左 |
| 对齐 | 标签左对齐，数字右对齐，垂直居中 | 数字不换行、不缩小以适应单元格 |
| 行高 | 标题 24 pt，单位 20 pt，留白 6 pt，列头 25 pt | 表头共四行，正文从第 5 行开始 |
| 正文 / 分组行高 | 22 pt / 29 pt | 长标签启用换行并单独加高；已验收长标签使用 49 pt |
| 标签列宽 | 242 px（样表导出列宽约 30.25） | 按实际标签与缩进调整，不截断 |
| 年度 / 累计列宽 | 111 px / 128 px（样表约 13.88 / 16） | 参数是起点；更长数字需增宽 |
| 数值栏前空隙 | 7 px 窄空列（样表约 0.88） | 用于分隔横线，灰底行的空隙同为灰色 |
| 网格线 | 隐藏 | 不加完整边框或竖线 |
| 默认视图 | 100% 缩放，展开全部明细 | 不用缩小字号换取同屏 |

像素宽与 Excel 字符宽的换算受默认字体、生成库和显示环境影响，表中约值仅记录样表导出结果。用其他库实现时，应按实际显示校准，不能把 111 px 直接写成列宽 111。

布局采用 `标签｜空隙｜金额｜空隙｜金额…`。八年加累计时：A 为项目，C/E/G/I/K/M/O/Q 为年度，S 为累计；B/D/F/H/J/L/N/P/R 为窄空列。空列不放数据、公式或竖线。它们用于还原数字栏之间断开的横线，并不增加业务字段。

### 灰底、横线与数字格式

行类型与缩进独立指定；不要靠标签含“小计”或行处于末尾来猜测。分组标题不参与交替计数，每组第一条数据灰底，随后灰白交替，小计和总计参与计数；已有显式行底时沿用。

| 行类型 | 标签/空隙单元格边框 | 每个金额单元格边框 |
|---|---|---|
| detail | 无 | 无 |
| subtotal | 无 | 上 `thin` |
| result | 无 | 上下 `thin` |
| total | 无 | 上 `thin`、下 `double` |
| section | 无 | 无，金额格留空 |

两位小数的原生数字格式：`#,##0.00_);(#,##0.00);0.00_);@`。正数与零末尾的 `_)` 为右括号预留宽度，负数用真实括号。整数精度对应 `#,##0_);(#,##0);0_);@`。精度按输入调整，不修改底层数值。默认在单位行注明币种，不给每个金额重复添加符号；需要符号时用同一数值单元格的原生会计数字格式，并为符号与括号留宽。

### 内嵌样式代码

如果当前环境提供 `@oai/artifact-tool`，可直接复用下面的样式函数。先将用户数据写入单元格，再调用函数设置样式；无需任何外部 CSS 或本项目文件。创建工作簿、公式计算、导出与校验由生成环境完成。使用其他工具时逐项映射本章参数，不重新设计。

输入 `rows` 是按原始顺序展开的语义行：`label` 为原始标签，`kind` 为上表行类型，`indent` 为 0–3，`band` 为可选显式布尔值，`heightPt` 为可选实测行高。`columns` 包含列头 `label`、`decimals` 和可选 `widthPx`；累计列标记 `role: "cumulative"`。金额值和公式独立写入 `numericColumns` 返回的单元格，`section` 行不写金额。

```js
// XLSX_STYLE_IMPLEMENTATION
export const XLSX_STYLE = Object.freeze({
  paper: '#FFFFFF', ink: '#000000', band: '#EFEFEF',
  font: 'Microsoft YaHei', bodyPt: 10.5, titlePt: 11, headerPt: 10,
  labelPx: 242, gapPx: 7, numberPx: 111, cumulativePx: 128,
  bodyHeightPt: 22, sectionHeightPt: 29,
});

export function columnName(index) { // one-based
  let name = '';
  for (; index > 0; index = Math.floor((index - 1) / 26))
    name = String.fromCharCode(65 + (index - 1) % 26) + name;
  return name;
}

export function accountingFormat(decimals) {
  if (!Number.isInteger(decimals) || decimals < 0 || decimals > 15)
    throw new Error('Provide the original numeric precision.');
  const fraction = decimals ? '.' + '0'.repeat(decimals) : '';
  return `#,##0${fraction}_);(#,##0${fraction});0${fraction}_);@`;
}

export function applyFinancialStyle(sheet, { title, unitText, labelHeader, columns, rows }) {
  if (!columns.length || !rows.length) throw new Error('Empty table.');
  const t = XLSX_STYLE;
  const numericColumns = columns.map((_, i) => columnName(3 + 2 * i));
  const lastColumn = numericColumns.at(-1), lastRow = rows.length + 4;
  const range = (address) => sheet.getRange(address);
  const line = { style: 'thin', color: t.ink };
  sheet.showGridLines = false;
  range(`A1:${lastColumn}${lastRow}`).format = {
    font: { name: t.font, size: t.bodyPt, color: t.ink, bold: false },
    fill: t.paper, verticalAlignment: 'center', rowHeight: t.bodyHeightPt,
  };
  range(`A1:A${lastRow}`).format.columnWidthPx = t.labelPx;
  columns.forEach((column, i) => {
    const gap = columnName(2 + 2 * i), col = numericColumns[i];
    range(`${gap}1:${gap}${lastRow}`).format.columnWidthPx = t.gapPx;
    range(`${col}1:${col}${lastRow}`).format.columnWidthPx = column.widthPx ??
      (column.role === 'cumulative' ? t.cumulativePx : t.numberPx);
    range(`${col}5:${col}${lastRow}`).setNumberFormat(accountingFormat(column.decimals));
    range(`${col}5:${col}${lastRow}`).format.horizontalAlignment = 'right';
    range(`${col}5:${col}${lastRow}`).format.wrapText = false;
  });
  // Only these presentation rows are merged; user data begins below them.
  for (const [row, text, size, height, bold] of [
    [1, title, t.titlePt, 24, true], [2, unitText, t.bodyPt, 20, false],
  ]) {
    sheet.mergeCells(`A${row}:${lastColumn}${row}`);
    range(`A${row}`).values = [[text]];
    range(`A${row}:${lastColumn}${row}`).format = {
      horizontalAlignment: 'center', rowHeight: height, font: { size, bold },
    };
  }
  range(`A3:${lastColumn}3`).format.rowHeight = 6;
  range(`A4:${lastColumn}4`).format = {
    font: { size: t.headerPt, bold: true }, rowHeight: 25, horizontalAlignment: 'center',
  };
  range('A4').values = [[labelHeader]];
  range('A4').format.horizontalAlignment = 'left';
  columns.forEach((column, i) => {
    const cell = range(`${numericColumns[i]}4`);
    cell.values = [[column.label]];
    cell.format.borders = { bottom: line };
  });
  let stripe = 0;
  rows.forEach((row, i) => {
    const r = i + 5, whole = range(`A${r}:${lastColumn}${r}`);
    range(`A${r}`).values = [[row.label]];
    range(`A${r}`).format.horizontalAlignment = 'left';
    range(`A${r}`).format.wrapText = true;
    if (row.kind === 'section') {
      stripe = 0;
      whole.format.rowHeight = row.heightPt ?? t.sectionHeightPt;
      return;
    }
    const band = row.band ?? (stripe % 2 === 0);
    stripe++;
    whole.format.fill = band ? t.band : t.paper;
    const estimatedHeight = row.label.length > 24 ? 49 :
      row.label.length > 17 && row.indent === 2 ? 35 : t.bodyHeightPt;
    whole.format.rowHeight = row.heightPt ?? estimatedHeight;
    for (const col of numericColumns) {
      if (row.kind === 'subtotal') range(`${col}${r}`).format.borders = { top: line };
      if (row.kind === 'result') range(`${col}${r}`).format.borders = { top: line, bottom: line };
      if (row.kind === 'total') range(`${col}${r}`).format.borders = {
        top: line, bottom: { style: 'double', color: t.ink },
      };
    }
  });
  sheet.freezePanes.freezeRows(4);
  sheet.freezePanes.freezeColumns(1);
  // Apply the native settings below before delivery; indentation/grouping are not omitted.
  return { numericColumns, lastColumn, lastRow,
    labelIndents: rows.map((row, i) => ({ cell: `A${i + 5}`, indent: row.indent ?? 0 })) };
}
```

长标签的字符数判断只是样表的初始估计，不能当作任意文本的自动行高算法。生成后必须用最长标签验收，必要时提高 `heightPt` 或增宽标签列；标题与单位行过长时也应换行并加高。

### 原生冻结、缩进、分组与打印的落盘约定

生成工具支持这些原生属性时直接设置；若其 API 缺少对应能力，可在导出的 OOXML 中补充。以下是实现契约，需使用 XML 解析器维护命名空间、属性和元素顺序，不用字符串替换整份文件：

- **冻结**：首列及前四行。`sheetView/pane` 对应 `xSplit="1" ySplit="4" topLeftCell="B5" activePane="bottomRight" state="frozen"`。默认 `zoomScale="100"`、`showGridLines="0"`。窄窗口使用 Excel 自身水平滚动，不隐藏业务列。
- **缩进**：为每个标签单元格的格式设置 `alignment horizontal="left" vertical="center" wrapText="1" indent="0/1/2/3"`。若通过 OOXML 补充，复制该单元格现有 `cellXfs/xf` 后修改，维护 `applyAlignment="1"`、`cellXfs@count` 和单元格的 `s` 引用；不能修改共享格式而连带改变其他标签。保留原有字体、行底和数字格式。
- **分组**：仅在数据明确提供分类时，将每类的连续明细行设为 `outlineLevel="1"`，分组标题及小计留在层级 0；默认不设置 hidden，保持全部展开。`sheetPr/outlinePr` 设置 `summaryBelow="1" showOutlineSymbols="1"`，`sheetFormatPr` 设置 `outlineLevelRow="1"`，`sheetView` 设置 `showOutlineSymbols="1"`。左侧级别 1 收起明细，级别 2 恢复明细。不要把空行、下组标题或小计纳入折叠范围。
- **打印**：宽表使用 A4 横向，`pageSetup paperSize="9" orientation="landscape" fitToWidth="1" fitToHeight="0"`，`sheetPr/pageSetUpPr fitToPage="1"`。只限制为一页宽，允许纵向多页；不强压整张长表为一页。
- **打印范围**：工作簿定义名称 `_xlnm.Print_Area` 指向该工作表实际报表矩形，`_xlnm.Print_Titles` 指向 `$1:$4`；设置正确的零起始 `localSheetId`，并用单引号包裹工作表名、双写名称内的单引号。八年样表范围是 `$A$1:$S$72`，其他数据按实际末行末列生成，不能固定为 72 行。
- **页边距**：左右 0.25 英寸，上下 0.35 英寸，页眉页脚 0.15 英寸；`printOptions horizontalCentered="1" gridLines="0" headings="0"`。打印缩放可能使纸面字号变小，应查看打印预览，必要时改用更大纸张。
- **重算**：设置自动计算并请求打开时完整重算；仍应在导出前计算和核对公式结果，不能把打开后重算当作未验证公式的补救。

OOXML 的同名单例元素必须更新或替换，不能追加重复节点。特别是导出文件通常已有 `pageMargins`；需要按 `printOptions → pageMargins → pageSetup` 的模式顺序放置。`definedNames` 应位于 `calcPr` 之前。重复节点曾使样表触发 Excel 修复提示，已在交付前修正；后续生成必须验证正常打开且无需修复。本章不要求固定某一种补丁脚本。

### 跨平台与验收边界

XLSX 的视图能力与 HTML 不同：原生冻结窗格替代 sticky；Excel 滚动条替代网页滚动容器；行大纲提供明细收起/展开，但不等同于网页“展开全表”改变容器高度。手机 Excel 不会自动切换为 HTML 的单年卡片或两年对比视图，单年分析页属于另外指定的工作表需求。

交付前核对数据行数、原始数值、单位、精度、分组、合计关系和公式错误；在临时副本或可恢复的输入上验证更改明细会更新小计及累计。查看最大金额、负数、零、长中文标签、小计和总计，不能出现 `####`、截断、金额换行或缺失双线。验收冻结边界及折叠后仍保留小计。只报告实际验证过的应用和行为。

原型的 Windows Excel 验收覆盖打开、显示结果、滚动与折叠。新工作簿需按实际数据和阅读环境重新核对。
