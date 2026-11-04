---
title: StyleSet
---

# StyleSet

分别设置组件在悬停、按下、禁用等状态下的外观。

```cpp
button.style(StyleSet{
    .normal   = {.bgFill = {.color = 0x3367D6}},
    .hovered  = {.bgFill = {.color = 0x2855B4}},
    .pressed  = {.bgFill = {.color = 0x1F438F}},
    .focused  = {.border = {.width = 2, .color = 0x8AB4F8}},
    .disabled = {.opacity = 96},
});
```

## 字段

| 字段 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `normal` | `Style` | `{}` | 默认 |
| `hovered` | `Style` | `{}` | 鼠标悬停 |
| `pressed` | `Style` | `{}` | 按下 |
| `focused` | `Style` | `{}` | 获得焦点 |
| `focusKey` | `Style` | `{}` | 键盘获得焦点 |
| `checked` | `Style` | `{}` | 选中 |
| `disabled` | `Style` | `{}` | 禁用 |
| `mixed` | `Style` | `{}` | 部分选中 |
| `expanded` | `Style` | `{}` | 展开 |

留空的状态不改变。每个状态的字段规则见 [Style](/styling/style)。

## 切换状态

```cpp
widget.state(StyleState::Checked, true);
```

## 跟随主题的默认样式

`themeStyle(provider)` 注册一个返回 `StyleSet` 的函数。组件创建、切换主题和 DPI 变化时都会重新调用它，适合编写依赖主题的样式：

```cpp
widget.themeStyle([] {
  return StyleSet{.normal = {.bgFill = {.color = currentTheme().surface()}}};
});
```

`style()` 设置的值覆盖 `themeStyle()` 的结果。完整覆盖顺序见 [组件语法](/core/syntax-design#覆盖顺序)。

## 相关页面

- [Style](/styling/style)
- [Theme](/styling/theme)
- [样式过渡](/styling/transition)
