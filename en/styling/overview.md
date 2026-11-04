---
title: Styling Overview
---

# Styling Overview

Apply background, border, rounded corners, shadow and other visual properties to widgets.

```cpp
card.style({
    .bgFill = {.color = 0xFFFFFF},
    .border = {.width = 1, .color = 0xDADCE0},
    .radius = 8,
});
```

## Which one to use

| Use case | Use |
| --- | --- |
| Apply appearance in one state | [Style](/en/styling/style) |
| Apply appearance in hover, pressed, disabled etc. states separately | [StyleSet](/en/styling/style-set) |
| Temporarily stack one style layer and undo later | [StyleOverride](/en/styling/style#styleoverride) |
| Uniformly change colors, rounded corners, font sizes for all widgets | [Theme](/en/styling/theme) |
| Animate color changes during state transitions | [Style Transitions](/en/styling/transition) |
| Frosted glass, 3D tilt, theme transition animation | [Visual Effects](/en/styling/effects) |
| Circular, star-shaped, or non-rectangular widgets | [Shape](/en/styling/shape) |

## Follow theme

When color is a fixed value, it stays unchanged after theme switch. When color is a `ThemeRole`, it automatically uses the new theme's color after theme switch:

```cpp
title.textColor(ThemeRole::TextPrimary);
panel.bg(ThemeRole::Surface);
```

Size units are logical pixels, automatically scaled with DPI.

## Related Pages

- [Style](/en/styling/style)
- [Theme](/en/styling/theme)
- [Constants](/en/core/constants)
