---
title: CSS 支持范围
---

# CSS 支持范围

[HTML 布局](/core/html-layout) 支持的标签、选择器和 CSS 属性。未列出的内容在 `Strict` 模式下按错误处理。

## 标签

| 类别 | 标签 |
| --- | --- |
| 容器 | `html`、`body`、`div`、`main`、`section`、`article`、`aside`、`header`、`footer`、`nav`、`figure`、`figcaption`、`blockquote` |
| 文字 | `p`、`h1`–`h6`、`span`、`pre`、`code`、`kbd`、`br` |
| 文字样式 | `b`、`strong`（粗体）、`em`、`i`（斜体）、`u`（下划线）、`s`、`del`（删除线）、`mark`（高亮） |
| 交互 | `button`、`a` |
| 列表 | `ul`、`ol`、`li` |
| 图片 | `img`、静态 `svg` |
| 样式 | `style`、`<link rel="stylesheet">` |

`figure`、`blockquote` 默认外边距为 `1em 40px`。

## 选择器

| 类别 | 支持 |
| --- | --- |
| 基本 | 标签、类、ID、组合器 |
| 结构 | `:root`、`:first-child`、`:last-child`、`:only-child` 及对应 `-of-type` |
| 序号 | `:nth-child()`、`:nth-last-child()`、`:nth-of-type()`、`:nth-last-of-type()`，接受 `odd`、`even`、`An+B` |
| 否定 | `:not()`，可嵌套，可写选择器列表 |
| 伪元素 | `::before`、`::after`，`content` 支持字符串和 `attr(name)` |

不支持：`:empty`、`:is()`、`:where()`、`nth-*(... of S)`、`:hover` 等交互伪类。

计算序号时隐藏元素计入，文本和注释不计入。

## 媒体查询

`@media`、嵌套 `@media` 和 `<style media="…">` 支持：

| 项目 | 支持 |
| --- | --- |
| 媒体类型 | `screen`、`all` |
| 逻辑 | `not`、`only`、`and`、逗号 |
| 条件 | `width`、`height` 及 `min-`、`max-` 形式 |
| 单位 | `px`（`0`–`1000000`）或无单位 `0` |

条件按父组件内容区的宽高计算，不是窗口或屏幕尺寸。尺寸变化时自动重新匹配。

```css
.columns { display:flex; gap:22px; }
@media (max-width:720px) {
  .columns { flex-direction:column; }
  .side-image { display:none; }
}
```

限制：

- 不支持 `em` 等相对单位、`width < 720px` 范围语法和其他媒体特征。
- 条件内的 `display` 只能在隐藏和恢复之间切换，不能把 `block` 改成 `flex`。需要响应式 Flex 时，把 `display:flex` 写在条件外。

## 盒模型与尺寸

| 属性 | 支持 |
| --- | --- |
| `width`、`height` | 长度、百分比、`auto` |
| `min-width`、`min-height` | 长度、百分比、`auto` |
| `max-width`、`max-height` | 长度、百分比、`none` |
| `padding`、`margin` | 长度、百分比，`margin` 可为 `auto` 和负值 |
| `box-sizing` | `content-box`、`border-box` |

不支持 `min-content`、`max-content`、`fit-content`。

### 长度单位

| 写法 | 支持 |
| --- | --- |
| 单位 | `px`、`%`、`em`、`rem`、`vw`、`vh` 等可换算的单位 |
| 表达式 | `calc()`、`min()`、`max()`、`clamp()`，结果须能写成"百分比 + 像素"，例如 `calc(100% - 24px)` |

CSS 像素随 DPI 缩放。

## 块布局

块元素纵向排列，`margin: 0 auto` 可水平居中。

上下相邻的块外边距会合并，规则与浏览器相同：两个正值取较大者，正负值相加。`24px` 与 `18px` 合并为 `24px`，`24px` 与 `-8px` 合并为 `16px`。

以下情况不合并：

- 水平外边距
- Flex 子项之间
- 页面根元素、Flex 子项、`overflow` 不为 `visible` 的元素与其子元素之间

## Flex

| 属性 | 支持 |
| --- | --- |
| `display` | `flex`、`inline-flex` |
| `flex-direction` | `row`、`column` 及 `-reverse` |
| `flex-wrap` | `nowrap`、`wrap`、`wrap-reverse` |
| `flex`、`flex-grow`、`flex-shrink` | 非负数 |
| `flex-basis` | `auto`、`content`、长度 |
| `order` | 整数 |
| `justify-content` | `flex-start`、`flex-end`、`center`、`space-between`、`space-around`、`space-evenly` |
| `align-items`、`align-self` | `flex-start`、`flex-end`、`center`、`stretch`；`align-self` 另支持 `auto` |
| `align-content` | `flex-start`、`flex-end`、`center`、`space-between`、`space-around`、`stretch` |
| `gap`、`row-gap`、`column-gap` | 非负长度，一个或两个值；`normal` 为 `0` |

不支持：`baseline` 对齐、`safe`、`unsafe`、百分比 `gap`。

`order` 只改变显示顺序，不改变 Tab 焦点顺序和列表编号。

## 定位与 Grid

| 属性 | 支持 |
| --- | --- |
| `position` | `static`、`relative`、`absolute` |
| `top`、`right`、`bottom`、`left` | 长度、百分比 |
| `display: grid` | 仅限 `place-items: center` 居中单个子元素 |

`absolute` 元素的直接父元素必须设置 `position`，相对父元素的内边框定位。

不支持：`fixed`、`sticky`、Grid 轨道、多子项 Grid、`inline-grid`、`float`。

## 溢出与滚动

| 属性 | 支持 |
| --- | --- |
| `overflow` | 一个值同时设两个方向，两个值依次为横、纵 |
| `overflow-x`、`overflow-y` | `visible`、`hidden`、`auto`、`scroll` |

| 值 | 行为 |
| --- | --- |
| `visible` | 不裁剪 |
| `hidden` | 裁剪，不能滚动 |
| `auto` | 内容超出时可滚动，滚动条在操作时显示 |
| `scroll` | 可滚动，滚动条常显 |

一个方向为 `visible`、另一个不是时，`visible` 按 `auto` 处理。不支持 `clip`。

滚动条浮在内容上，不占布局空间，颜色跟随主题。桌面端用滚轮或拖动滚动条滚动，触屏设备拖动内容滚动。

```css
.gallery { display:flex; gap:12px; overflow-x:auto; overflow-y:hidden; }
.notes   { height:112px; overflow:hidden auto; }
```

## 文字

| 属性 | 支持 |
| --- | --- |
| `font-size` | 大于 `0`，不超过 `1024px` |
| `font-weight`、`font-style` | 粗体、斜体 |
| `line-height` | 不小于字体高度 |
| `color` | 颜色 |
| `text-align` | `left`、`center`、`right` |
| `text-decoration` | `underline`、`line-through` |
| `background-color`（行内文字） | 纯色高亮 |
| `white-space` | 见下表 |
| `vertical-align` | `baseline` 或长度，正值上移；仅用于整体换行的行内元素 |

| `white-space` | 合并空白 | 保留换行 | 自动换行 |
| --- | --- | --- | --- |
| `normal` | 是 | 否 | 是 |
| `nowrap` | 是 | 否 | 否 |
| `pre` | 否 | 是 | 否 |
| `pre-wrap` | 否 | 是 | 是 |
| `pre-line` | 是 | 是 | 是 |

文字使用应用字体，不支持 `font-family`。字形和断行位置可能与浏览器略有差异。

行内元素需要内外边距、边框、圆角、阴影或背景图时，设置 `display:inline-block` 或 `inline-flex`，它会作为一个整体参与换行。

## 列表

| 项目 | 支持 |
| --- | --- |
| `ul` | 默认 `disc` |
| `ol` | 默认 `decimal`，支持 `start`、`reversed` |
| `li` | `value` 重设当前及后续编号 |
| `list-style-type` | `disc`、`circle`、`square`、`decimal`、`none` |
| `list-style-position` | `outside` |

列表默认上下外边距 `1em`，左内边距 `40px`。隐藏条目不计入编号，嵌套列表单独编号。

不支持：`inside`、其他编号格式、图片标记、`type` 属性、`display:inline` 列表。

## 图片

| 项目 | 支持 |
| --- | --- |
| 尺寸 | 不设置时使用图片原始尺寸；只设一边时按比例计算另一边 |
| `width`、`height` 属性 | 作为默认尺寸，CSS 可覆盖 |
| `object-fit` | `fill`（默认）、`contain`、`cover`、`none` |
| `alt` | 作为无障碍名称 |
| SVG | 静态图形和 `currentColor` |

图片默认随文字换行，设置 `display:block` 后独占一行。只显示静态帧；可用格式取决于构建时启用的解码器。图片加载失败时不显示 `alt` 文字，整页加载失败。

## 背景

| 属性 | 支持 |
| --- | --- |
| `background-color` | 颜色、`transparent`、带透明度的颜色 |
| `background-image` | 一个 `url()`，或最多四层渐变 |
| `background-size` | `auto`、`contain`、`cover`、一或两个长度/百分比 |
| `background-position` | 一或两个长度、百分比或方向关键字 |
| `background-repeat` | `repeat`、`no-repeat`、`repeat-x`、`repeat-y` |
| `background-origin` | `border-box`、`padding-box`（默认）、`content-box` |
| `background-clip` | `border-box` |
| `background-attachment` | `scroll` |
| `background` | 以上属性的简写 |

渐变：

| 项目 | 支持 |
| --- | --- |
| 类型 | `linear-gradient()`、`radial-gradient()` |
| 色标 | 每层两个，位置 `0%`–`100%` |
| 线性 | 支持角度 |
| 径向 | 必须写半径 |

不支持：多张背景图、图片与渐变混用、`space`、`round`、颜色提示、插值色彩空间、渐变层的 `size` 和 `position`。

## 边框与效果

| 属性 | 支持 |
| --- | --- |
| `border` | 实线；可以只设部分边，各边宽度和颜色须相同 |
| `border-radius` | 四角相同；`50%` 为圆形 |
| `box-shadow` | `none` 或一层；外阴影支持扩展值，`inset` 内阴影扩展值须为 `0`；有偏移时须有模糊半径 |
| `opacity` | `0`–`1` 或百分比，作用于元素及其子元素 |
| `backdrop-filter` | `none` 或 `blur(长度)`，`0`–`254px` |

`backdrop-filter` 模糊元素后方的内容，元素自身的背景、边框和文字保持清晰，需配合半透明背景使用。

渐变、阴影和模糊的效果可能与浏览器略有差异，阴影深浅受主题影响。

## CSS 变量

```css
:root { --space:20px; --surface:rgba(18,27,46,.65); }
.toolbar { gap:var(--space); background:var(--surface); }
@media (max-width:720px) { :root { --space:12px; } }
```

| 项目 | 支持 |
| --- | --- |
| 定义 | `--name: 值`，区分大小写；`--hiyui-` 前缀保留 |
| 引用 | `var(--name)`、`var(--name, 默认值)`，可嵌套 |
| 关键字 | `initial`、`inherit`、`unset` |

变量未定义或循环引用时使用默认值。变量可以为空，空变量不会使用默认值。

不能用变量的位置：`display`、选择器、属性名、媒体查询条件。

## 外部样式表

| 写法 | 说明 |
| --- | --- |
| `<link rel="stylesheet" href="…" media="…">` | 路径相对 `baseUrl` |
| `@import url(…) 媒体条件;` | 写在其他规则之前，路径相对当前 CSS 文件 |

CSS 必须是 UTF-8。同一地址在一个页面内只读取一次。循环导入、`alternate`、`disabled` 样式表和非 `text/css` 类型会报错。

## 数值上限

| 项目 | 上限 |
| --- | --- |
| 长度绝对值、行高、flex 系数 | `1000000` |
| `font-size` | `1024px` |
| 单次变量展开 | `HtmlLoadOptions::maxBytes` |
| 变量和 `@import` 嵌套 | `HtmlLoadOptions::maxDepth` |
| 背景图缩放 | 每个方向 `1/256` 到 `256` 倍 |

超出上限时诊断码为 `LimitExceeded`。

## 网页导入

`WebImport` 模式会跳过以下内容并记为警告，其他不支持的内容仍按错误处理。

| 类别 | 跳过的内容 |
| --- | --- |
| 文字效果 | `text-shadow`、`font-family`、`letter-spacing`、`text-transform`、`word-break`、`text-decoration-color/style/thickness`、`text-underline-offset/position`、`-webkit-font-smoothing`、`-moz-osx-font-smoothing` |
| 视觉效果 | `filter`、`outline` 系列、`mix-blend-mode`、`background-blend-mode`、`transform` |
| 交互 | `cursor`、`user-select`、`:hover`、`:active`、`:focus`、`:focus-visible` 规则 |
| 动画 | `animation`、`transition` 系列、`@keyframes` |
| 滚动条 | `scrollbar-width`、浏览器滚动条选择器 |
| 脚本 | `script` 内容、`on*` 属性 |
| 未知标签 | 按普通容器或行内文字处理，保留 `id`、选择器匹配和子内容 |

几处效果会降级并记为警告：四角不同的圆角统一使用左上角半径；多层阴影只保留第一层。

表单、表格、视频和嵌入内容不会自动转换，需要用 [自定义标签](/core/html-layout#自定义标签) 映射到组件。

## 不支持

脚本、页面跳转、`@supports`、`float`、完整 Grid、`fixed`/`sticky` 定位、`overflow: clip`、`revert`、`revert-layer`。

## 相关页面

- [HTML 布局](/core/html-layout)
- [RichText](/widgets/rich-text)
- [文档列表](/widgets/list-block)
