---
title: 视觉效果
---

# 视觉效果

毛玻璃、鼠标跟随的 3D 倾斜、带动画的主题切换。

## 毛玻璃

模糊组件后面的内容：

```cpp
panel.style({.backdrop = {
    .blurRadius = 16, .opacity = 200, .tint = 0xFFFFFF, .tintOpacity = 32}});
```

| `Backdrop` 字段 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `blurRadius` | `int` | `HIYUI_NONE_INT` | 模糊半径，逻辑像素，`2`–`254`；`0` 关闭 |
| `opacity` | `uint8_t` | `200` | 模糊层透明度 |
| `tint` | `RGBA` | `HIYUI_NONE` | 叠加的颜色 |
| `tintOpacity` | `uint8_t` | `40` | 叠加颜色的透明度 |
| `sampleBehind` | `bool` | `false` | 见下表 |

| `sampleBehind` | 组件有背景 | 组件无背景 |
| --- | --- | --- |
| `false` | 模糊组件自己的背景 | 模糊后面的内容 |
| `true` | 模糊后面的内容，组件背景盖在模糊层上 | 模糊后面的内容 |

`sampleBehind = true` 相当于 CSS 的 `backdrop-filter`，通常配合半透明背景使用。

### GlassEffect

不经过 `Style` 直接挂载毛玻璃：

```cpp
GlassEffect::attach(panel.raw(), {.blurRadius = 16, .opacity = 200});
GlassEffect::detach(panel.raw());
```

| 方法 | 返回 | 说明 |
| --- | --- | --- |
| `attach(obj, backdrop, source = {})` | `void` | 挂载；`source` 为空时模糊后面的内容，填写 `bgFill` 或 `bgImage` 时模糊这张底图 |
| `detach(obj)` | `void` | 移除 |
| `invalidateCache(obj)` | `void` | 立即重新采样 |
| `isAttached(obj)` | `bool` | 是否已挂载 |

组件尺寸变化时自动更新模糊结果。

## 3D 倾斜

鼠标在组件上移动时，组件朝鼠标方向倾斜；鼠标移出后回正。头文件 `<hiyui/effect/tilt_effect.h>`。

```cpp
TiltEffect::attach(card.raw(), {.maxAngleX = 12, .maxAngleY = 12});
```

| `TiltParams` 字段 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `maxAngleX`、`maxAngleY` | `float` | `10` | 最大倾斜角度，度；`0` 固定该方向 |
| `perspective` | `float` | `900` | 视距，像素；越大透视越弱 |
| `followDurationMs` | `uint32_t` | `160` | 跟随鼠标的动画时长，毫秒 |
| `releaseDurationMs` | `uint32_t` | `450` | 回正的动画时长，毫秒 |
| `animate` | `bool` | `true` | `false` 时立即到位、立即回正 |

| 方法 | 返回 | 说明 |
| --- | --- | --- |
| `attach(obj, params = {})` | `void` | 挂载；重复调用更新参数 |
| `detach(obj)` | `void` | 移除并立即回正 |
| `reset(obj)` | `void` | 立即回正，保持挂载 |
| `isAttached(obj)` | `bool` | 是否已挂载 |

- 只响应鼠标，触摸不触发。鼠标离开窗口或窗口失去焦点时回正。
- 倾斜不改变布局。点击、输入、光标位置都跟随倾斜后的画面。
- 组件尺寸、样式或父容器变化时回正，组件销毁时自动移除。
- 可以和毛玻璃同时使用。

## 主题切换过渡

切换主题时，旧画面以动画方式消失。全局动画关闭时直接切换。

```cpp
ThemeTransition::setEffect(std::make_unique<SlideRevealEffect>());
ThemeTransition::play(DarkTheme, TransitionDirection::LeftToRight);
```

| 效果 | 时长 | 说明 |
| --- | --- | --- |
| `SlideRevealEffect` | 200ms | 旧画面向一侧滑出，默认效果 |
| `CrossFadeEffect` | 300ms | 旧画面淡出 |
| `RectRevealEffect` | 240ms | 从指定组件开始，以圆形向外扩散 |

`RectRevealEffect` 从触发切换的组件开始扩散，传 `nullptr` 时从屏幕中心开始：

```cpp
ThemeTransition::setEffect(std::make_unique<RectRevealEffect>(themeButton.raw()));
ThemeTransition::play(DarkTheme, TransitionDirection::LeftToRight);
```

`TransitionDirection` 有 `LeftToRight` 和 `RightToLeft` 两个值。

### 保持部分区域可见

过渡动画覆盖整个屏幕。需要某块区域在动画期间始终显示新画面时，设置排除区：

```cpp
ThemeTransition::setExclusionZone({.x = 0, .y = 0, .w = 200, .h = 48});
ThemeTransition::clearExclusionZone();
```

| `ExclusionZone` 字段 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `x`、`y` | `int` | `0` | 左上角 |
| `w`、`h` | `int` | `0` | 宽高 |
| `circular` | `bool` | `false` | `true` 时为圆形，圆心是矩形中心，半径是 `min(w, h) / 2` |

`setExclusionObj(obj)` 用组件的位置和大小作为排除区。

### 自定义效果

继承 `TransitionEffect`，实现 `prepare()` 和 `update()`，传给 `setEffect()`。

## 相关页面

- [Style](/styling/style)
- [Theme](/styling/theme)
- [动画](/widgets/animation)
