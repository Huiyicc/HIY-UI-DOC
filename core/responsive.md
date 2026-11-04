---
title: 响应式布局
---

# 响应式布局

按父容器尺寸切换布局，查询窗口可用区域和输入方式，在宽屏、窄屏之间切换导航。

```cpp
const LayoutRule rules[] = {
  {.minWidth = 320, .values = {.fields = LayoutField::Flow, .flow = FlexFlow::Row}},
};
actions.init(parent).fillWidth().layoutRules({
  .base = {.fields = LayoutField::Flow, .flow = FlexFlow::Column},
  .rules = rules,
  .count = 1,
});
```

父容器内容宽度小于 320 时纵向排列，达到 320 时横向排列。

| 需求 | 使用 | 头文件 |
| --- | --- | --- |
| 按父容器尺寸改方向、间距、尺寸、显隐 | `layoutRules()` | `<hiyui/core/layout_rules.h>` |
| 读取内容尺寸、窗口可用区域、输入方式 | `layoutEnvironment()`、`onEnvironmentChange()` | `<hiyui/core/responsive.h>` |
| 只需要判断宽窄 | `viewportMetrics()` | `<hiyui/core/responsive.h>` |
| 宽屏停靠导航、窄屏抽屉导航 | `WindowFrame` | `<hiyui/widget/window_frame.h>` |

## 容器布局规则

| 方法 | 返回 | 说明 |
| --- | --- | --- |
| `layoutRules(rules)` | `Widget &` | 按直接父容器的尺寸匹配；换父容器后跟随新父容器 |
| `layoutRules(host, rules)` | `Widget &` | 按指定祖先的尺寸匹配；不能是自身、子孙或已销毁的组件 |
| `clearLayoutRules()` | `Widget &` | 移除规则，仍由规则控制的字段恢复为 `base` 的值；重复调用无效果 |

匹配过程：

1. 从 `base` 开始。
2. 按数组顺序检查每条规则，宽高条件都满足的规则覆盖其标记的字段。
3. 尺寸变化后重新匹配。

### 使用规则

- 尺寸取父容器的内容区，单位为逻辑像素，不含边框和内边距。
- 父容器的宽高须由外层布局或固定尺寸决定，不能依靠受规则控制的子组件撑开。
- 每个组件只保留一组规则，再次调用会替换旧规则。
- `rules` 数组在调用时复制，调用后即可释放。可以在挂载前调用。
- 配置无效时保留原规则。无效的情况有：字段位未知、枚举或数值非法、下界为负、有限上界小于下界。
- 切换时组件不重建，输入内容和焦点保留。隐藏的子树不响应点击，也不参与焦点切换。
- 主题和 DPI 变化后，规则继续生效，长度随缩放更新。
- 用 `width()`、`padding()` 等方法手动设置某个字段后，规则不再控制该字段。之后清除或替换规则，也不会改回这个字段。

### LayoutRules

| 字段 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `base` | `LayoutValues` | `{}` | 初始值；`base.fields` 决定规则可以控制哪些字段 |
| `rules` | `const LayoutRule *` | `nullptr` | 规则数组 |
| `count` | `size_t` | `0` | 规则数量；`0` 时只应用 `base` |

默认值 `{}` 等同于清除规则。

### LayoutRule

| 字段 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `minWidth` | `int` | `0` | 宽度下界，包含 |
| `maxWidth` | `int` | `HIYUI_AUTO` | 宽度上界，不包含；`HIYUI_AUTO` 表示不限 |
| `minHeight` | `int` | `0` | 高度下界，包含 |
| `maxHeight` | `int` | `HIYUI_AUTO` | 高度上界，不包含；`HIYUI_AUTO` 表示不限 |
| `values` | `LayoutValues` | `{}` | 命中时覆盖的值；`values.fields` 必须是 `base.fields` 的子集 |

上界与下界相等时，该规则永远不会命中。

### LayoutValues

只有 `fields` 中标记的字段生效，其余字段忽略。

| 字段 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `fields` | `LayoutField` | `None` | 要控制的字段，用 `\|` 组合 |
| `flow` | `FlexFlow` | `Row` | 排列方向 |
| `gap` | `int` | `0` | 子组件间距 |
| `paddingX` | `int` | `0` | 左右内边距 |
| `paddingY` | `int` | `0` | 上下内边距 |
| `width` | `LayoutLength` | `{}` | 宽度 |
| `height` | `LayoutLength` | `{}` | 高度 |
| `minWidth` | `int` | `0` | 最小宽度 |
| `minHeight` | `int` | `0` | 最小高度 |
| `maxWidth` | `int` | `HIYUI_AUTO` | 最大宽度；`HIYUI_AUTO` 表示不限 |
| `maxHeight` | `int` | `HIYUI_AUTO` | 最大高度；`HIYUI_AUTO` 表示不限 |
| `flex` | `int` | `0` | 分配剩余空间的比例，`0`–`255` |
| `hidden` | `bool` | `false` | 隐藏组件及其子组件 |

长度单位均为逻辑像素，不能为负。最小尺寸大于最大尺寸时，按最小尺寸布局。内容超出父容器时不会自动出现滚动条，需要滚动时把父容器设为滚动容器。

`LayoutField` 的值与上表字段一一对应：`Flow`、`Gap`、`PaddingX`、`PaddingY`、`Width`、`Height`、`MinWidth`、`MinHeight`、`MaxWidth`、`MaxHeight`、`Flex`、`Hidden`，`None` 表示不控制任何字段。

### LayoutLength

| 字段 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `kind` | `LayoutLengthKind` | `Content` | 长度类型 |
| `value` | `int` | `0` | 数值 |

| `LayoutLengthKind` 值 | 说明 |
| --- | --- |
| `Content` | 按内容计算，忽略 `value` |
| `Logical` | `value` 为逻辑像素 |
| `Percent` | `value` 为父容器内容区的百分比，`0`–`100` |

## 环境查询

`layoutEnvironment(widget)` 返回组件当前的内容尺寸、缩放比例、输入方式和所属窗口区域。

```cpp
LayoutEnvironment env = layoutEnvironment(panel);
if (env.valid && env.contentWidth < 480) compact();
```

- 返回最近一次布局的结果，调用时不会触发布局。需要最新值时，先调用 `widget.updateLayout()`。
- 组件未挂载或已销毁时，返回默认值，此时 `valid` 为 `false`。
- 只在 UI 线程调用。

| 字段 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `valid` | `bool` | `false` | 查询是否有效 |
| `contentWidth` | `int` | `0` | 内容宽度，逻辑像素，不含边框和内边距 |
| `contentHeight` | `int` | `0` | 内容高度，逻辑像素，不含边框和内边距 |
| `scale` | `float` | `1.0f` | 逻辑像素到物理像素的倍率 |
| `input` | `InputCapabilities` | `{}` | 输入方式 |
| `window` | `WindowArea` | `{}` | 所属窗口的区域 |

嵌套容器根据 `contentWidth` 和 `contentHeight` 排列，不要使用窗口宽度。

### 窗口区域

`WindowArea` 中的矩形以窗口客户区左上角为原点，单位为逻辑像素。用于子容器前，需要换算成子容器自己的坐标。

| 字段 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `valid` | `bool` | `false` | 是否找到所属窗口 |
| `safeArea` | `LogicalRect` | `{}` | 不被窗口装饰和系统保留区遮挡的区域；圆形屏幕上为内接矩形 |
| `availableArea` | `LogicalRect` | `{}` | 安全区域中再去掉键盘遮挡后的最大矩形 |
| `keyboardArea` | `LogicalRect` | `{}` | 键盘遮挡区域 |
| `safeAreaKnown` | `bool` | `false` | 平台是否报告了安全区域 |
| `keyboardAreaKnown` | `bool` | `false` | 平台是否报告了键盘区域；为 `true` 且区域为空表示键盘已关闭 |
| `shape` | `DisplayShape` | `Unknown` | 屏幕形状：`Unknown`、`Rectangle`、`Circle` |

- `LogicalRect` 包含 `x`、`y`、`width`、`height`，默认均为 `0`，宽或高为 `0` 表示空区域。
- 键盘区域未知时，`availableArea` 等于 `safeArea`。
- 未知不等于没有遮挡，不能当作已经避开了遮挡区域。
- 库不会自动把 `availableArea` 应用到普通容器。

### 输入方式

`InputCapabilities` 中的多种输入方式可以同时可用。

| 字段 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `pointer` | `CapabilityState` | `Unknown` | 鼠标等精确指针，不含触摸模拟的鼠标 |
| `touch` | `CapabilityState` | `Unknown` | 触摸屏 |
| `keyboard` | `CapabilityState` | `Unknown` | 键盘，包括屏幕键盘 |
| `encoder` | `CapabilityState` | `Unknown` | 旋钮 |

| `CapabilityState` 值 | 说明 |
| --- | --- |
| `Unknown` | 平台未报告 |
| `Unavailable` | 没有该输入方式 |
| `Available` | 可以使用 |

`Unknown` 不能当作 `Unavailable`。不要因为某种输入方式未知就去掉唯一的操作入口。

| 平台 | 报告的内容 |
| --- | --- |
| SDL 桌面、Android | 安全区域和已连接的输入设备；尚未使用过的触摸屏为 `Unknown` |
| Linux FBDEV | 按键和旋钮；无法区分鼠标与触摸时，两项为 `Unknown` |
| 浏览器及其他 | 未报告的字段为 `Unknown`；内容尺寸可以正常查询 |

### 环境通知

```cpp
panel.onEnvironmentChange([](const LayoutEnvironment &env) {
  updateColumns(env.contentWidth);
});
```

- 第一次布局完成后触发一次，之后在尺寸、DPI、窗口区域、输入方式或所属窗口变化时触发。环境与上次相同时不触发。
- 回调可以接收 `const LayoutEnvironment &`，也可以不带参数。`env` 在回调返回后失效，需要保留时复制一份。
- 可以在挂载前订阅。组件换父容器后，订阅随之更新。
- 重复调用会追加回调，组件销毁时自动解除。
- 第二个参数传 `EventHandle *` 可以获得解绑句柄。句柄析构时不会自动解绑；需要离开作用域时自动解绑，使用 `ScopedEventHandle`。
- 回调中可以解绑，也可以销毁组件。

## viewportMetrics

只需要判断宽屏还是窄屏时使用。

```cpp
ViewportMetrics m = viewportMetrics(page, {.wideMinWidth = 840});
bool wide = m.widthClass == LayoutWidthClass::Wide;
```

| 字段 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `width` | `int` | `0` | 组件宽度，逻辑像素，含边框和内边距 |
| `height` | `int` | `0` | 组件高度，逻辑像素，含边框和内边距 |
| `widthClass` | `LayoutWidthClass` | `Narrow` | 宽度小于 `wideMinWidth` 为 `Narrow`，否则为 `Wide` |

`LayoutBreakpoints::wideMinWidth` 默认为 `720`，必须大于 `0`。组件无效时返回宽高为 `0` 的 `Narrow`。

## WindowFrame

窗口框架包含页头、导航和内容三个区域。宽屏时导航停靠在一侧，窄屏时导航改为抽屉。

```cpp
WindowFrame frame({.navigationWidth = 220});
frame.init(window);

FrameHeader header;
header.init(frame);
FrameNavigationToggle toggle;
toggle.init(header);

FrameNavigation navigation;
navigation.init(frame);
FrameContent content;
content.init(frame);
```

- `FrameHeader`、`FrameNavigation`、`FrameContent` 各自最多创建一个，并且必须是框架的直接子组件。
- 宽窄切换只移动区域、改变导航的显示方式，区域内的组件保留。
- 是否宽屏按框架自身的内容宽度判断。
- `FrameNavigationToggle` 必须放在框架内部，只在导航为抽屉时显示，点击后打开或关闭抽屉。
- 抽屉打开时，窗口的返回操作先关闭抽屉，不会触发页面后退。见 [返回请求](/core/event-system#返回请求)。

### Props 参数表

| 字段 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `wideMinWidth` | `int` | `720` | 内容宽度达到该值时使用宽屏布局，必须大于 `0` |
| `narrowNavigation` | `FrameNavigationPresentation` | `Drawer` | 窄屏时导航的显示方式 |
| `wideNavigation` | `FrameNavigationPresentation` | `Docked` | 宽屏时导航的显示方式 |
| `navigationEdge` | `FrameNavigationEdge` | `Left` | 导航在左侧还是右侧：`Left`、`Right` |
| `navigationWidth` | `int` | `196` | 停靠导航的宽度；`HIYUI_AUTO` 表示按内容 |
| `drawerWidth` | `int` | `320` | 抽屉的最大宽度 |
| `drawerMaxWidthPercent` | `int` | `82` | 抽屉宽度最多占框架宽度的百分比 |
| `scrimOpacity` | `uint8_t` | `112` | 抽屉背后遮罩的透明度 |
| `animated` | `bool` | `true` | 抽屉开关时是否播放动画 |
| `dockedNavigationFullHeight` | `bool` | `false` | 停靠导航是否占满整个高度，延伸到页头位置 |

| `FrameNavigationPresentation` 值 | 说明 |
| --- | --- |
| `Docked` | 停靠在一侧，内容区占用剩余宽度 |
| `Drawer` | 从边缘滑出，背后显示遮罩 |
| `Hidden` | 隐藏导航 |

`FrameNavigationToggle` 的 Props：

| 字段 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `iconCodepoint` | `uint32_t` | `0` | 图标；`0` 使用 `HIYUI_ICON_MENU` |
| `iconSize` | `uint32_t` | `20` | 图标尺寸 |
| `size` | `int` | `40` | 按钮尺寸 |
| `bg` | `uint32_t` | `HIYUI_DEFAULT` | 背景色 |
| `textColor` | `uint32_t` | `HIYUI_DEFAULT` | 图标颜色 |

### 运行时方法表

| 方法 | 返回 | 说明 |
| --- | --- | --- |
| `widthClass()` | `LayoutWidthClass` | 当前为宽屏还是窄屏 |
| `openNavigation()` | `WindowFrame &` | 打开抽屉 |
| `closeNavigation()` | `WindowFrame &` | 关闭抽屉 |
| `toggleNavigation()` | `WindowFrame &` | 切换抽屉的开关状态 |
| `navigationOpen()` | `bool` | 抽屉已打开或正在打开时为 `true` |

导航不是抽屉时，后三个方法不起作用，`navigationOpen()` 返回 `false`。

## 相关页面

- [跨端任务与布局](/guide/cross-platform)
- [布局](/widgets/layout)
- [列表详情](/widgets/list-detail)
- [Widget](/core/widget)
- [常量与哨兵值](/core/constants)
