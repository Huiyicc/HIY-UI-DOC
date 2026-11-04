---
title: 布局
---

# 布局

| 组件 | 排列方式 |
| --- | --- |
| [Box](#box) | 不排列，子组件自己定位 |
| [VBox、HBox](#vbox-与-hbox) | 纵向、横向排列 |
| [FlowBox](#flowbox) | 横向排列，放不下时换行 |
| [Spacer](#spacer) | 占满剩余空间 |
| [BoxLayout](#boxlayout) | 给任意组件设置盒模型和 Flex 布局 |

Props 在 `init(parent)` 时生效。`init(parent, props)` 传入的属性替换构造时的属性。`init` 返回组件自身，可以继续链式调用。

## Box

不设排列方向，用于叠放、绝对定位或作为带样式的容器。

```cpp
Box overlay({.width = 320, .height = 180, .padding = 12});
overlay.init(parent);

Label({.text = "标题"}).init(overlay).align(Anchor::TopLeft);
Button({.text = "关闭"}).init(overlay).align(Anchor::TopRight);
```

| 字段 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `width` | `int` | `HIYUI_AUTO` | 宽度，自动时按内容 |
| `height` | `int` | `HIYUI_AUTO` | 高度，自动时按内容 |
| `bg` | `uint32_t` | `HIYUI_DEFAULT` | 背景色 |
| `radius` | `int` | `0` | 圆角 |
| `borderWidth` | `int` | `0` | 边框宽度 |
| `borderColor` | `uint32_t` | `HIYUI_DEFAULT` | 边框颜色 |
| `padding` | `int` | `0` | 内边距 |
| `margin` | `int` | `0` | 外边距 |

## VBox 与 HBox

`VBox` 纵向排列，`HBox` 横向排列。

```cpp
VBox profile({.padding = 16, .gap = 12});
profile.init(parent);

Label({.text = "个人资料"}).init(profile);

HBox actions({.gap = 8});
actions.init(profile);
Button({.text = "取消"}).init(actions);
Button({.text = "保存"}).init(actions);
```

两者的 Props 字段相同：

| 字段 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `padding` | `int` | `0` | 内边距 |
| `gap` | `int` | `0` | 子组件间距 |
| `margin` | `int` | `0` | 外边距 |
| `bg` | `uint32_t` | `HIYUI_DEFAULT` | 背景色 |
| `radius` | `uint32_t` | `HIYUI_DEFAULT` | 圆角 |
| `align` | `Align` | `Start` | 排列方向上的对齐 |
| `scroll` | `ScrollMode` | `Off` | 滚动方式 |

| `Align` 值 | 说明 |
| --- | --- |
| `Start` | 靠起点 |
| `Center` | 居中 |
| `End` | 靠终点 |
| `SpaceBetween` | 两端贴边，中间间距相等 |
| `SpaceAround` | 每个子组件两侧间距相等 |
| `SpaceEvenly` | 所有间距相等 |

| `ScrollMode` 值 | 说明 |
| --- | --- |
| `Off` | 不滚动 |
| `Auto` | 内容超出时滚动，方向自动判断 |
| `Horizontal` | 只横向滚动 |
| `Vertical` | 只纵向滚动 |
| `Both` | 两个方向都可滚动 |

## FlowBox

横向排列，一行放不下时换行。

```cpp
FlowBox cards({.gap = 8, .minChildWidth = 160, .childGrow = true});
cards.init(parent);

Card({.title = "A"}).init(cards);
Card({.title = "B"}).init(cards);
```

| 字段 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `padding` | `int` | `0` | 内边距 |
| `gap` | `int` | `0` | 子组件间距 |
| `margin` | `int` | `0` | 外边距 |
| `bg` | `uint32_t` | `HIYUI_DEFAULT` | 背景色 |
| `radius` | `uint32_t` | `HIYUI_DEFAULT` | 圆角 |
| `align` | `Align` | `Start` | 行内水平对齐 |
| `crossAlign` | `Align` | `Start` | 行与行之间的垂直对齐 |
| `minChildWidth` | `int` | `0` | 子组件最小宽度，`0` 不限制 |
| `maxChildWidth` | `int` | `0` | 子组件最大宽度，`0` 不限制 |
| `childGrow` | `bool` | `false` | 子组件拉伸，填满行内剩余空间 |
| `scroll` | `ScrollMode` | `Off` | 滚动方式 |

`minChildWidth`、`maxChildWidth`、`childGrow` 在子组件挂载时应用。

## Spacer

放在 `HBox` 或 `VBox` 中，占满剩余空间。

```cpp
HBox bar({.gap = 8});
bar.init(parent);

Label({.text = "文档"}).init(bar);
Spacer().init(bar);
Button({.text = "保存"}).init(bar);
```

## 尺寸

| 方法 | 效果 |
| --- | --- |
| `width(HIYUI_AUTO)`、`height(HIYUI_AUTO)` | 按内容计算 |
| `fillWidth()`、`fillHeight()`、`fill()` | 占满父容器内容区 |
| `flex(grow)` | 在 `HBox`、`VBox` 中按比例分剩余空间；`0` 不参与 |
| `minimumSize(w, h)` | 最小尺寸；`0` 不限制 |
| `maxWidth(w)`、`maxHeight(h)` | 最大尺寸；`HIYUI_AUTO` 取消限制 |

- 最小尺寸大于最大尺寸时，按最小尺寸。
- 最大尺寸不会自动产生滚动，需要滚动时设置 `scroll`。
- 需要分配剩余空间或滚动的方向，父容器要有确定的尺寸。

内容区占满宽度，编辑区最宽 640：

```cpp
VBox content({.padding = 16, .gap = 12, .scroll = ScrollMode::Vertical});
content.init(parent).fill();

VBox editor({.gap = 12});
editor.init(content).fillWidth().maxWidth(640);
```

根据父容器宽度切换方向、间距或显隐，使用 [`layoutRules()`](/core/responsive#容器布局规则)。宽屏双栏、窄屏单栏，使用 [ListDetail](/widgets/list-detail)。

## BoxLayout

`boxLayout()` 给任意组件设置宽高、内外边距、Flex 排列、换行、间距、溢出和定位，与 CSS 盒模型对应。[HTML 布局](/core/html-layout) 内部使用同一套规则。该接口不需要打开 HTML 或 XML 构建选项。

```cpp
#include <hiyui/core/box_layout.h>

Box row;
row.init(parent).boxLayout({
  .width = {BoxUnit::Percent, 100},
  .padding = {{BoxUnit::Pixel, 12}, {BoxUnit::Pixel, 16},
              {BoxUnit::Pixel, 12}, {BoxUnit::Pixel, 16}},
  .flow = BoxFlow::Row,
  .crossAlign = BoxAlign::Center,
  .wrap = true,
  .rowGap = 8,
  .columnGap = 12,
});
```

| 方法 | 返回 | 说明 |
| --- | --- | --- |
| `boxLayout(BoxLayout)` | `Widget &` | 设置盒布局；再次调用时整体替换；配置无效时保留原设置 |
| `clearBoxLayout()` | `Widget &` | 恢复设置前的布局、尺寸和溢出；重复调用无操作 |

- 可以在 `init()` 之前调用，配置会复制保存。
- 在 UI 线程调用。
- 不要和 `flow()`、`layoutRules()` 同时作用于同一个组件。
- 子组件或文字变化后自动重新布局。

### BoxLength

所有长度都用 `BoxLength` 表示，单位为逻辑像素。

| 字段 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `unit` | `BoxUnit` | `Auto` | `Auto`、`Pixel`、`Percent`（`100` 表示 100%） |
| `value` | `float` | `0` | 数值 |
| `offset` | `float` | `0` | 换算后再加的像素，用于 `calc(100% - 24px)` 这类写法 |
| `minimum` | `float` | 负无穷 | 结果下限 |
| `maximum` | `float` | 正无穷 | 结果上限；与下限冲突时以下限为准 |

`BoxEdges` 依次为 `top`、`right`、`bottom`、`left`，每边是一个 `BoxLength`，默认 `0px`。百分比相对于父容器内容宽度。

### BoxLayout 字段

| 字段 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `width`、`height` | `BoxLength` | `Auto` | 自动宽度占满可用宽度，自动高度按内容 |
| `minWidth`、`minHeight` | `BoxLength` | `Auto` | 最小尺寸 |
| `maxWidth`、`maxHeight` | `BoxLength` | `Auto` | 最大尺寸，`Auto` 不限制 |
| `padding` | `BoxEdges` | 四边 `Auto` | `Auto` 保留组件自带的内边距 |
| `margin` | `BoxEdges` | 四边 `0` | 外边距，可为负 |
| `borderBox` | `bool` | `true` | `true` 时宽高包含边框和内边距 |
| `flow` | `BoxFlow` | `Block` | 子组件排列：`Block` 纵向堆叠，`Row`、`Column` 为 Flex |
| `reverse` | `bool` | `false` | 反向排列 |
| `wrap` | `bool` | `false` | 换行 |
| `wrapReverse` | `bool` | `false` | 反向换行 |
| `mainAlign` | `BoxAlign` | `Start` | 主轴对齐，对应 `justify-content` |
| `crossAlign` | `BoxAlign` | `Stretch` | 交叉轴对齐，对应 `align-items` |
| `lineAlign` | `BoxAlign` | `Stretch` | 多行对齐，对应 `align-content` |
| `rowGap`、`columnGap` | `float` | `0` | 行间距、列间距 |
| `grow` | `float` | `0` | 作为 Flex 子项时分配剩余空间的比例 |
| `shrink` | `float` | `1` | 作为 Flex 子项时空间不足的收缩比例 |
| `basis` | `BoxLength` | `Auto` | 作为 Flex 子项时的初始尺寸 |
| `basisContent` | `bool` | `false` | 初始尺寸按内容计算，对应 `flex-basis: content` |
| `order` | `int` | `0` | 作为 Flex 子项时的显示顺序，不影响焦点顺序 |
| `selfAlign` | `BoxAlign` | `Auto` | 单独覆盖父级的 `crossAlign` |
| `overflow` | `BoxOverflow` | `Visible` | 两个方向的溢出处理 |
| `overflowX`、`overflowY` | `BoxOverflow` | `Default` | 单独设置一个方向；`Default` 使用 `overflow` |
| `position` | `BoxPosition` | `Flow` | `Flow` 正常排列；`Relative` 相对原位置偏移；`Absolute` 相对父组件定位，不占位置 |
| `inset` | `BoxEdges` | 四边 `Auto` | `Relative`、`Absolute` 的偏移量 |
| `marginCollapse` | `BoxMarginCollapse` | `Separate` | 纵向外边距是否合并，仅 `Block` 有效 |

尺寸和内边距不能为负。数值绝对值不超过 `1000000`。

| `BoxAlign` 值 | 说明 |
| --- | --- |
| `Auto` | 仅 `selfAlign` 使用，跟随父级 |
| `Start`、`End` | 按排列方向的起点、终点；`reverse` 时对调 |
| `PhysicalStart`、`PhysicalEnd` | 固定为左/上、右/下，不随 `reverse` 变化 |
| `Center` | 居中 |
| `Stretch` | 拉伸 |
| `SpaceBetween`、`SpaceAround`、`SpaceEvenly` | 分配间距，同 `Align` |

| `BoxOverflow` 值 | 说明 |
| --- | --- |
| `Visible` | 不裁剪 |
| `Hidden` | 裁剪，不能滚动 |
| `Auto` | 超出时可滚动 |
| `Scroll` | 可滚动，滚动条常显 |

一个方向为 `Visible`、另一个不是时，`Visible` 按 `Auto` 处理。

### 外边距合并

`marginCollapse` 控制 `Block` 排列时上下外边距是否合并。合并后取最大的正值加最小的负值：`24` 与 `18` 合并为 `24`，`24` 与 `-8` 合并为 `16`。

| `BoxMarginCollapse` 值 | 说明 |
| --- | --- |
| `Separate` | 不合并，外边距相加 |
| `Siblings` | 相邻子组件之间合并，首尾外边距留在容器内 |
| `Block` | 和浏览器一样，父子之间、空组件上下也合并；父组件也要设为 `Block` |

以下情况不合并：容器有边框或内边距的一侧；设置了高度或最小高度的底边；Flex 子项；`overflow` 不是 `Visible` 的容器与其子组件。

## 相关页面

- [响应式布局](/core/responsive)
- [列表详情](/widgets/list-detail)
- [Widget](/core/widget)
- [常量与哨兵值](/core/constants)
