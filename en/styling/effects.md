---
title: Visual Effects
---

# Visual Effects

Frosted glass, mouse-following 3D tilt, theme transition animation.

## Frosted glass

Blur content behind widget:

```cpp
panel.style({.backdrop = {
    .blurRadius = 16, .opacity = 200, .tint = 0xFFFFFF, .tintOpacity = 32}});
```

| `Backdrop` Field | Type | Default | Description |
| --- | --- | --- | --- |
| `blurRadius` | `int` | `HIYUI_NONE_INT` | Blur radius in logical pixels, `2`–`254`; `0` disables |
| `opacity` | `uint8_t` | `200` | Blur layer opacity |
| `tint` | `RGBA` | `HIYUI_NONE` | Overlay color |
| `tintOpacity` | `uint8_t` | `40` | Overlay color opacity |
| `sampleBehind` | `bool` | `false` | See table below |

| `sampleBehind` | Widget has background | Widget no background |
| --- | --- | --- |
| `false` | Blur widget's own background | Blur content behind |
| `true` | Blur content behind, widget background on top | Blur content behind |

`sampleBehind = true` is like CSS `backdrop-filter`, usually paired with semi-transparent background.

### GlassEffect

Attach frosted glass without using `Style`:

```cpp
GlassEffect::attach(panel.raw(), {.blurRadius = 16, .opacity = 200});
GlassEffect::detach(panel.raw());
```

| Method | Return | Description |
| --- | --- | --- |
| `attach(obj, backdrop, source = {})` | `void` | Attach; when `source` is empty, blur content behind; when `source` has `bgFill` or `bgImage`, blur that base image |
| `detach(obj)` | `void` | Remove |
| `invalidateCache(obj)` | `void` | Resample immediately |
| `isAttached(obj)` | `bool` | Whether attached |

Blur cache auto-updates when widget size changes.

## 3D tilt

Widget tilts toward mouse when hovering, springs back after leaving. Header `<hiyui/effect/tilt_effect.h>`.

```cpp
TiltEffect::attach(card.raw(), {.maxAngleX = 12, .maxAngleY = 12});
```

| `TiltParams` Field | Type | Default | Description |
| --- | --- | --- | --- |
| `maxAngleX`, `maxAngleY` | `float` | `10` | Maximum tilt angle in degrees; `0` fixes that direction |
| `perspective` | `float` | `900` | View distance in pixels; larger weakens perspective |
| `followDurationMs` | `uint32_t` | `160` | Follow mouse animation duration in milliseconds |
| `releaseDurationMs` | `uint32_t` | `450` | Spring back animation duration in milliseconds |
| `animate` | `bool` | `true` | `false` jumps to target and resets on leave |

| Method | Return | Description |
| --- | --- | --- |
| `attach(obj, params = {})` | `void` | Attach; repeated calls update parameters |
| `detach(obj)` | `void` | Remove and immediately straighten |
| `reset(obj)` | `void` | Immediately straighten, stay attached |
| `isAttached(obj)` | `bool` | Whether attached |

- Only mouse triggers; touch does not. Mouse leaving window or losing focus straightens.
- Tilt does not change layout. Clicks, input, cursor position follow tilted visuals.
- Resets when widget size, style, or parent changes. Auto-removes on destruction.
- Works with frosted glass.

## Theme switch transition

Switch theme with animation. Global animation off means direct switch.

```cpp
ThemeTransition::setEffect(std::make_unique<SlideRevealEffect>());
ThemeTransition::play(DarkTheme, TransitionDirection::LeftToRight);
```

| Effect | Duration | Description |
| --- | --- | --- |
| `SlideRevealEffect` | 200ms | Old visual slides out, default |
| `CrossFadeEffect` | 300ms | Old visual fades out |
| `RectRevealEffect` | 240ms | Circle expands from widget |

`RectRevealEffect` expands from trigger widget, pass `nullptr` to expand from screen center:

```cpp
ThemeTransition::setEffect(std::make_unique<RectRevealEffect>(themeButton.raw()));
ThemeTransition::play(DarkTheme, TransitionDirection::LeftToRight);
```

`TransitionDirection` has `LeftToRight` and `RightToLeft`.

### Keep area visible during transition

Transition animation covers entire screen. Set exclusion zone to keep area showing new theme:

```cpp
ThemeTransition::setExclusionZone({.x = 0, .y = 0, .w = 200, .h = 48});
ThemeTransition::clearExclusionZone();
```

| `ExclusionZone` Field | Type | Default | Description |
| --- | --- | --- | --- |
| `x`, `y` | `int` | `0` | Top-left corner |
| `w`, `h` | `int` | `0` | Width, height |
| `circular` | `bool` | `false` | `true` makes it circular, center at rectangle center, radius `min(w, h) / 2` |

`setExclusionObj(obj)` uses widget position and size as exclusion zone.

### Custom effect

Inherit `TransitionEffect`, implement `prepare()` and `update()`, pass to `setEffect()`.

## Related Pages

- [Style](/en/styling/style)
- [Theme](/en/styling/theme)
- [Animation](/en/widgets/animation)
