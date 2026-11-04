---
title: 样式概览
---

# 样式概览

给组件设置背景、边框、圆角、阴影等外观。

```cpp
card.style({
    .bgFill = {.color = 0xFFFFFF},
    .border = {.width = 1, .color = 0xDADCE0},
    .radius = 8,
});
```

## 选哪个

| 需求 | 使用 |
| --- | --- |
| 设置一种状态下的外观 | [Style](/styling/style) |
| 分别设置悬停、按下、禁用等状态 | [StyleSet](/styling/style-set) |
| 临时叠加一层样式，之后撤销 | [StyleOverride](/styling/style#styleoverride) |
| 统一修改所有组件的颜色、圆角、字号 | [Theme](/styling/theme) |
| 状态切换时颜色渐变 | [样式过渡](/styling/transition) |
| 毛玻璃、3D 倾斜、主题切换动画 | [视觉效果](/styling/effects) |
| 圆形、星形等非矩形组件 | [Shape](/styling/shape) |

## 跟随主题

颜色写固定值时，切换主题后不变。写 `ThemeRole` 时，切换主题后自动使用新主题的颜色：

```cpp
title.textColor(ThemeRole::TextPrimary);
panel.bg(ThemeRole::Surface);
```

尺寸单位是逻辑像素，随 DPI 自动缩放。

## 相关页面

- [Style](/styling/style)
- [Theme](/styling/theme)
- [常量与哨兵值](/core/constants)
