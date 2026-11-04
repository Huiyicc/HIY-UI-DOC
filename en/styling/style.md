---
title: Style
---

# Style

Describe the appearance of a widget in one state. Fields that are not filled do not change the widget's original style.

```cpp
panel.style({
    .bgFill = {.color = rgba(0xFFFFFF, 180)},
    .radius = 12,
    .shadow = {.offset = {0, 2}, .blur = 10, .opacity = 36},
});
```

## Fields

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `color` | `RGBA` | `HIYUI_NONE` | Text color |
| `fontSize` | `int` | `HIYUI_NONE_INT` | Font size |
| `fontStyle` | `FontStyle` | `Unset` | `Normal`, `Bold`, `Italic`, `BoldItalic`; displays regular font if not supported |
| `lineHeight` | `float` | `-1` | Line height multiplier, `0.5`–`4`; `0` restores font line height, negative values do not set |
| `lineHeightPx` | `float` | `-1` | Line height in logical pixels; `0` restores font line height, negative values do not set. Whichever is set later between `lineHeight` and this takes effect |
| `bgFill` | `BgFill` | `{}` | Background color and gradient, see [Background](#background) |
| `bgImage` | `BgImage` | `{}` | Background image, see [Background Image](#background-image) |
| `backdrop` | `Backdrop` | `{}` | Background blur, see [Visual Effects](/en/styling/effects#frosted-glass) |
| `overlay` | `Overlay` | `{}` | Semi-transparent color `color` layered on background |
| `border` | `Border` | `{}` | Border, see [Border](#border) |
| `shadow` | `Shadow` | `{}` | Shadow, see [Shadow](#shadow) |
| `radius` | `int` | `HIYUI_NONE_INT` | Rounded corners; `HIYUI_RADIUS_CIRCLE` is half the shorter side |
| `padH`, `padV` | `int` | `HIYUI_NONE_INT` | Horizontal, vertical padding |
| `marginH`, `marginV` | `int` | `HIYUI_NONE_INT` | Horizontal, vertical margin |
| `opacity` | `int` | `HIYUI_NONE_INT` | Overall opacity `0`–`255`, includes children |
| `transition` | `int` | `HIYUI_NONE_INT` | State transition duration in milliseconds; `0` disables animation |

Size units are logical pixels. See [Constants](/en/core/constants) for sentinel values.

## Setting and clearing

| Usage | Effect |
| --- | --- |
| Omitted | Do not change, keep widget's original value |
| `HIYUI_NONE`, `HIYUI_NONE_INT` | Do not change |
| Explicit value like `0` | Override original value |

To disable an effect:

| Usage | Effect |
| --- | --- |
| `.border = {.width = 0}` | Remove border |
| `.shadow = {.opacity = 0}` | Remove shadow |
| `.backdrop = {.blurRadius = 0}` | Disable background blur |
| `.bgImage = {.clear = true}` | Remove background image |
| `.transition = 0` | Remove transition animation |

`backdrop`, `bgImage`, `gradient`, `shadow` replace the entire group when set, not merge field-by-field with original values. `border` width, color, and sides are independent.

## Merge

`with()` returns a new merged `Style`, commonly used to derive state styles from a base style:

```cpp
Style pressed = base.with({.bgFill = {.color = 0xD2E3FC}});
```

When Props, shortcut methods, and `style()` set the same property, the later call takes effect.

## Background

Drawing order from bottom to top: background color → gradient → background image → border and content.

| `BgFill` Field | Type | Default | Description |
| --- | --- | --- | --- |
| `color` | `RGBA` | `HIYUI_NONE` | Background color, transparency from alpha |
| `gradient` | `Gradient` | `{}` | Single-layer gradient |
| `layers` | `Gradient[4]` | `{}` | Multi-layer gradients, top to bottom |
| `layerCount` | `int` | `-1` | `-1` do not change, `0` clear, `1`–`4` use first N layers and ignore `gradient` |

| `Gradient` Field | Type | Default | Description |
| --- | --- | --- | --- |
| `dir` | `GradDir` | `None` | `None`, `Vertical`, `Horizontal`, `Linear`, `Radial` |
| `from`, `to` | `RGBA` | `HIYUI_NONE` | Start and end colors |
| `mainStop`, `gradStop` | `uint8_t` | `0`, `255` | Start and end positions, `0`–`255` |
| `angle` | `float` | `180` | `Linear` angle; `0` is upward, clockwise increases |
| `centerX`, `centerY` | `BoxLength` | `50%` | `Radial` center |
| `radiusX`, `radiusY` | `BoxLength` | `50%` | `Radial` radius |

Multi-layer gradient component area must not exceed 4194304 physical pixels.

```cpp
panel.style({.bgFill = {.gradient = {
    .dir = GradDir::Linear, .from = 0x4F46E5, .to = 0x06B6D4, .angle = 135}}});
```

## Background Image

```cpp
panel.style({.bgImage = {.src = "background.png", .fit = BgImageFit::Cover}});
```

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `src` | `const void *` | `nullptr` | File path or image descriptor |
| `fit` | `BgImageFit` | `None` | Scaling mode, see table below |
| `width`, `height` | `BoxLength` | `Auto` | Explicit size; when set, `fit` is ignored; when only one side is set, the other is calculated proportionally |
| `positionX`, `positionY` | `BoxLength` | `Auto` | Position; `Auto` centers, percentage meanings match CSS |
| `repeat` | `BgImageRepeat` | `Default` | `None`, `Both`, `X`, `Y`; `Default` follows `tiled` |
| `tiled` | `bool` | `false` | Tile; only effective when `fit` is `None` |
| `origin` | `BgImageOrigin` | `Border` | Positioning area: `Border`, `Padding`, `Content` |
| `logicalSize` | `bool` | `false` | When `true`, image original size scales with DPI |
| `opacity` | `uint8_t` | `255` | Transparency |
| `recolor` | `RGBA` | `HIYUI_NONE` | Recolor |
| `recolorOpa` | `uint8_t` | `0` | Tint strength |
| `clear` | `bool` | `false` | When `src` is empty, `true` removes background image from lower layers |

| `BgImageFit` Value | Description |
| --- | --- |
| `None` | Original size |
| `Fill` | Stretch to fill, may distort |
| `Contain` | Scale to fit completely, may have padding |
| `Cover` | Scale to fill, may clip |

Pixel data in image descriptors must remain valid while the style is in use. Scaling ratio in each direction is between `1/256` and `256`.

## Border

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `width` | `int` | `HIYUI_NONE_INT` | Width; `0` means no border |
| `color` | `RGBA` | `HIYUI_NONE` | Color |
| `sides` | `BorderSide` | `Unset` | Which sides to draw, `Top`, `Right`, `Bottom`, `Left` can be combined with `\|`; `All` for all sides, `None` for no border; `Unset` keeps widget's original setting |

```cpp
row.style({.border = {.width = 1, .color = 0xE0E0E0, .sides = BorderSide::Bottom}});
```

## Shadow

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `offset.x`, `offset.y` | `int` | `0` | Offset, positive values go right and down |
| `blur` | `int` | `0` | Blur radius |
| `spread` | `int` | `0` | Outer shadow expansion, negative values shrink; inner shadow does not use |
| `color` | `RGBA` | `0x000000` | Color; `HIYUI_NONE` uses theme shadow color |
| `opacity` | `int` | `HIYUI_NONE_INT` | Opacity `0`–`255`; `0` does not display |
| `sides` | `ShadowSide` | `All` | Which sides to draw, `Top`, `Right`, `Bottom`, `Left` can be combined with `\|` |
| `placement` | `ShadowPlacement` | `Outer` | `Outer` for outer shadow, `Inset` for inner shadow |

Draw shadow only on right and bottom:

```cpp
panel.style({.shadow = {
    .offset = {0, 2}, .blur = 10, .opacity = 36,
    .sides = ShadowSide::Bottom | ShadowSide::Right}});
```

## StyleOverride

Temporarily stack one style layer, restores original style after destruction or calling `reset()`. Header `<hiyui/style/style_override.h>`.

```cpp
StyleOverride highlight(widget, {.bgFill = {.color = 0xFFF0C2}});
highlight.set({.color = 0x8A4C15});          // Change to only modify text color
highlight.reset();                           // Restore original
```

| Method | Return | Description |
| --- | --- | --- |
| `StyleOverride(widget, style = {})` | — | Stack on already-mounted widget; empty object if widget is not mounted |
| `set(style)` | `void` | Replace entire contents of this layer; unfilled fields use value from lower layer |
| `reset()` | `void` | Remove this layer; repeated calls have no effect |
| `operator bool()` | `bool` | `true` if this layer and widget are both valid |

- Multiple layers stack in creation order, later created on top.
- Move-only, cannot copy. After `reset()`, cannot be used again; recreate if needed.
- All operations have no effect after widget destruction, does not delete widget.
- Call on UI thread.
- When using pixel data for background image, pixels must remain valid during this layer's lifetime; file paths are copied.

## Related Pages

- [StyleSet](/en/styling/style-set)
- [Visual Effects](/en/styling/effects)
- [Style API](/en/api-reference/style/style)
