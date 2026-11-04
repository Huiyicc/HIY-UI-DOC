---
title: Style
---

# Style

描述组件在一种状态下的外观。没有填写的字段不改变组件原有样式。

```cpp
panel.style({
    .bgFill = {.color = rgba(0xFFFFFF, 180)},
    .radius = 12,
    .shadow = {.offset = {0, 2}, .blur = 10, .opacity = 36},
});
```

## 字段

| 字段 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `color` | `RGBA` | `HIYUI_NONE` | 文字颜色 |
| `fontSize` | `int` | `HIYUI_NONE_INT` | 字号 |
| `fontStyle` | `FontStyle` | `Unset` | `Normal`、`Bold`、`Italic`、`BoldItalic`；字体不支持时显示常规字体 |
| `lineHeight` | `float` | `-1` | 行高倍率，`0.5`–`4`；`0` 恢复字体行高，负值不设置 |
| `lineHeightPx` | `float` | `-1` | 行高，逻辑像素；`0` 恢复字体行高，负值不设置。与 `lineHeight` 后设置的生效 |
| `bgFill` | `BgFill` | `{}` | 背景色和渐变，见 [背景](#背景) |
| `bgImage` | `BgImage` | `{}` | 背景图，见 [背景图](#背景图) |
| `backdrop` | `Backdrop` | `{}` | 背景模糊，见 [视觉效果](/styling/effects#毛玻璃) |
| `overlay` | `Overlay` | `{}` | 盖在背景上的半透明色 `color` |
| `border` | `Border` | `{}` | 边框，见 [边框](#边框) |
| `shadow` | `Shadow` | `{}` | 阴影，见 [阴影](#阴影) |
| `radius` | `int` | `HIYUI_NONE_INT` | 圆角；`HIYUI_RADIUS_CIRCLE` 为短边的一半 |
| `padH`、`padV` | `int` | `HIYUI_NONE_INT` | 水平、垂直内边距 |
| `marginH`、`marginV` | `int` | `HIYUI_NONE_INT` | 水平、垂直外边距 |
| `opacity` | `int` | `HIYUI_NONE_INT` | 整体透明度 `0`–`255`，包含子组件 |
| `transition` | `int` | `HIYUI_NONE_INT` | 状态切换的过渡时长，毫秒；`0` 无动画 |

尺寸单位为逻辑像素。哨兵值见 [常量与哨兵值](/core/constants)。

## 设置与清除

| 写法 | 效果 |
| --- | --- |
| 不填 | 不改变，保留组件原值 |
| `HIYUI_NONE`、`HIYUI_NONE_INT` | 不改变 |
| `0` 等明确的值 | 覆盖原值 |

关闭某个效果：

| 写法 | 效果 |
| --- | --- |
| `.border = {.width = 0}` | 去掉边框 |
| `.shadow = {.opacity = 0}` | 去掉阴影 |
| `.backdrop = {.blurRadius = 0}` | 关闭背景模糊 |
| `.bgImage = {.clear = true}` | 去掉背景图 |
| `.transition = 0` | 去掉过渡动画 |

`backdrop`、`bgImage`、`gradient`、`shadow` 设置时整组替换，不与原值逐字段合并。`border` 的宽度、颜色和边各自独立。

## 合并

`with()` 返回合并后的新 `Style`，常用于从基础样式派生状态样式：

```cpp
Style pressed = base.with({.bgFill = {.color = 0xD2E3FC}});
```

Props、快捷方法和 `style()` 设置同一属性时，后调用的生效。

## 背景

绘制顺序从下到上：背景色 → 渐变 → 背景图 → 边框和内容。

| `BgFill` 字段 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `color` | `RGBA` | `HIYUI_NONE` | 背景色，透明度由 alpha 决定 |
| `gradient` | `Gradient` | `{}` | 单层渐变 |
| `layers` | `Gradient[4]` | `{}` | 多层渐变，从上到下 |
| `layerCount` | `int` | `-1` | `-1` 不改变，`0` 清除，`1`–`4` 使用前几层并忽略 `gradient` |

| `Gradient` 字段 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `dir` | `GradDir` | `None` | `None`、`Vertical`、`Horizontal`、`Linear`、`Radial` |
| `from`、`to` | `RGBA` | `HIYUI_NONE` | 起止颜色 |
| `mainStop`、`gradStop` | `uint8_t` | `0`、`255` | 起止位置，`0`–`255` |
| `angle` | `float` | `180` | `Linear` 角度；`0` 朝上，顺时针增加 |
| `centerX`、`centerY` | `BoxLength` | `50%` | `Radial` 中心 |
| `radiusX`、`radiusY` | `BoxLength` | `50%` | `Radial` 半径 |

多层渐变的组件面积不超过 4194304 物理像素。

```cpp
panel.style({.bgFill = {.gradient = {
    .dir = GradDir::Linear, .from = 0x4F46E5, .to = 0x06B6D4, .angle = 135}}});
```

## 背景图

```cpp
panel.style({.bgImage = {.src = "background.png", .fit = BgImageFit::Cover}});
```

| 字段 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `src` | `const void *` | `nullptr` | 文件路径或图片描述符 |
| `fit` | `BgImageFit` | `None` | 缩放方式，见下表 |
| `width`、`height` | `BoxLength` | `Auto` | 指定尺寸，设置后忽略 `fit`；只设一边时按比例计算另一边 |
| `positionX`、`positionY` | `BoxLength` | `Auto` | 位置；`Auto` 居中，百分比含义与 CSS 相同 |
| `repeat` | `BgImageRepeat` | `Default` | `None`、`Both`、`X`、`Y`；`Default` 按 `tiled` 决定 |
| `tiled` | `bool` | `false` | 平铺；仅 `fit` 为 `None` 时生效 |
| `origin` | `BgImageOrigin` | `Border` | 定位区域：`Border`、`Padding`、`Content` |
| `logicalSize` | `bool` | `false` | `true` 时图片原始尺寸随 DPI 缩放 |
| `opacity` | `uint8_t` | `255` | 透明度 |
| `recolor` | `RGBA` | `HIYUI_NONE` | 重新着色 |
| `recolorOpa` | `uint8_t` | `0` | 着色强度 |
| `clear` | `bool` | `false` | `src` 为空时，`true` 去掉下层的背景图 |

| `BgImageFit` 值 | 说明 |
| --- | --- |
| `None` | 原始尺寸 |
| `Fill` | 拉伸填满，可能变形 |
| `Contain` | 按比例完整显示，可能留白 |
| `Cover` | 按比例填满，可能裁剪 |

图片描述符的像素数据在样式使用期间必须保持有效。每个方向的缩放比例在 `1/256` 到 `256` 倍之间。

## 边框

| 字段 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `width` | `int` | `HIYUI_NONE_INT` | 宽度；`0` 无边框 |
| `color` | `RGBA` | `HIYUI_NONE` | 颜色 |
| `sides` | `BorderSide` | `Unset` | 绘制哪些边，`Top`、`Right`、`Bottom`、`Left` 可用 `\|` 组合；`All` 四边，`None` 不画；`Unset` 保留组件原设置 |

```cpp
row.style({.border = {.width = 1, .color = 0xE0E0E0, .sides = BorderSide::Bottom}});
```

## 阴影

| 字段 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `offset.x`、`offset.y` | `int` | `0` | 偏移，正值向右、向下 |
| `blur` | `int` | `0` | 模糊半径 |
| `spread` | `int` | `0` | 外阴影向外扩展，负值收缩；内阴影不使用 |
| `color` | `RGBA` | `0x000000` | 颜色；`HIYUI_NONE` 使用主题阴影色 |
| `opacity` | `int` | `HIYUI_NONE_INT` | 透明度 `0`–`255`；`0` 不显示 |
| `sides` | `ShadowSide` | `All` | 绘制哪些边，`Top`、`Right`、`Bottom`、`Left` 可用 `\|` 组合 |
| `placement` | `ShadowPlacement` | `Outer` | `Outer` 外阴影，`Inset` 内阴影 |

只在右边和底边绘制阴影：

```cpp
panel.style({.shadow = {
    .offset = {0, 2}, .blur = 10, .opacity = 36,
    .sides = ShadowSide::Bottom | ShadowSide::Right}});
```

## StyleOverride

临时叠加一层样式，析构或 `reset()` 后恢复原样。头文件 `<hiyui/style/style_override.h>`。

```cpp
StyleOverride highlight(widget, {.bgFill = {.color = 0xFFF0C2}});
highlight.set({.color = 0x8A4C15});          // 换成只改文字颜色
highlight.reset();                           // 恢复原样
```

| 方法 | 返回 | 说明 |
| --- | --- | --- |
| `StyleOverride(widget, style = {})` | — | 在已挂载的组件上叠加一层；组件未挂载时得到空对象 |
| `set(style)` | `void` | 替换这一层的全部内容；未填写的字段使用下层的值 |
| `reset()` | `void` | 移除这一层；重复调用无效果 |
| `operator bool()` | `bool` | 这一层和组件都有效时为 `true` |

- 多层按创建顺序叠加，后创建的在上面。
- 只能移动，不能复制。`reset()` 后不能再次使用，需要重新创建。
- 组件销毁后所有操作无效果，不会删除组件。
- 在 UI 线程调用。
- 背景图使用像素数据时，像素必须在这一层存在期间保持有效；文件路径会被复制。

## 相关页面

- [StyleSet](/styling/style-set)
- [视觉效果](/styling/effects)
- [Style API](/api-reference/style/style)
