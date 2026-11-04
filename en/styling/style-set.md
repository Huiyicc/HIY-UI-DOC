---
title: StyleSet
---

# StyleSet

Apply different styles to a widget in different states such as hover, pressed, or disabled.

```cpp
button.style(StyleSet{
    .normal   = {.bgFill = {.color = 0x3367D6}},
    .hovered  = {.bgFill = {.color = 0x2855B4}},
    .pressed  = {.bgFill = {.color = 0x1F438F}},
    .focused  = {.border = {.width = 2, .color = 0x8AB4F8}},
    .disabled = {.opacity = 96},
});
```

## Fields

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `normal` | `Style` | `{}` | Default state |
| `hovered` | `Style` | `{}` | Mouse hover |
| `pressed` | `Style` | `{}` | Pressed |
| `focused` | `Style` | `{}` | Focus |
| `focusKey` | `Style` | `{}` | Keyboard focus |
| `checked` | `Style` | `{}` | Checked |
| `disabled` | `Style` | `{}` | Disabled |
| `mixed` | `Style` | `{}` | Mixed (partially selected) |
| `expanded` | `Style` | `{}` | Expanded |

Unset states do not change the widget. Field rules for each state are in [Style](/en/styling/style).

## Toggle state

```cpp
widget.state(StyleState::Checked, true);
```

## Theme-following default styles

Call `themeStyle(provider)` to register a function that returns `StyleSet`. It is called when the widget is created, theme is switched, or DPI changes, making it suitable for writing theme-dependent styles:

```cpp
widget.themeStyle([] {
  return StyleSet{.normal = {.bgFill = {.color = currentTheme().surface()}}};
});
```

Values set by `style()` override the result of `themeStyle()`. See [Widget Syntax](/en/core/syntax-design#override-order) for the complete override order.

## Related Pages

- [Style](/en/styling/style)
- [Theme](/en/styling/theme)
- [Style Transitions](/en/styling/transition)
