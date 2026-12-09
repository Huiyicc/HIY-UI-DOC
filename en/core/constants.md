---
title: Constants
---

# Constants

## Sentinel Values

Sentinel values are special constants representing "auto" or "not set"; use only in fields and parameters documented to support them.

```cpp
Button({.text = "Save", .width = HIYUI_AUTO, .bg = HIYUI_DEFAULT});
```

| Constant | Value | Used For | Meaning |
| --- | --- | --- | --- |
| `HIYUI_AUTO` | `-1` | Size | Calculate by content; as max size removes limit |
| `HIYUI_DEFAULT` | `0xFFFFFFFE` | Color | Use theme color, updates with theme |
| `HIYUI_NONE` | `0xFFFFFFFF` | Color | Not set |
| `HIYUI_TRANSPARENT` | `0xFFFFFFFD` | Color | Transparent, ignore theme |
| `HIYUI_NONE_INT` | `-2` | Integer | Not set |
| `HIYUI_DEFAULT_INT` | `-3` | Integer | Restore component default |
| `HIYUI_RADIUS_CIRCLE` | `-4` | Corner radius | Half of short side |
| `HIYUI_NO_SELECTION` | `-1` | Index | No item selected |
| `HIYUI_VIDEO_TIME_UNKNOWN` | `-1` | Video time (ms) | Duration unknown |
| `HIYUI_CHART_POINT_NONE` | `2147483647` | ComboChart data | Missing value, retaining its category |
| `HIYUI_CHART_SERIES_NONE` | `-1` | ComboChart series | Adding a series failed |
| `HIYUI_CHART_CATEGORY_NONE` | `-1` | ComboChart selection | No selected category |

- `HIYUI_DEFAULT_INT` works with `fontSize()`, `radius()`, `padding()`, `margin()`, `opacity()`, `borderWidth()` and single-side padding/margin methods.
- `Video::durationMs()` returns `HIYUI_VIDEO_TIME_UNKNOWN` when duration unknown or not loaded; don't use it to calculate playback progress. This constant is only provided when FFmpeg is enabled.

## Layout Enums

| Enum | Purpose | Values |
| --- | --- | --- |
| `Align` | Main or cross axis alignment | `Start`, `Center`, `End`, `SpaceBetween`, `SpaceAround`, `SpaceEvenly` |
| `Anchor` | Nine-grid position relative to parent | `TopLeft`, `TopCenter`, `TopRight`, `LeftCenter`, `Center`, `RightCenter`, `BottomLeft`, `BottomCenter`, `BottomRight` |
| `Direction` | Arrangement direction | `Row`, `Column` |
| `FlexFlow` | Flex direction with wrapping | `Row`, `Column`, `RowWrap`, `ColumnWrap`, `RowReverse`, `ColumnReverse` |
| `TextAlign` | Text alignment in Checkbox, Radio, Dropdown | `Left`, `Center`, `Right` |
| `IndicatorSide` | Checkbox, Radio indicator position | `Left`, `Right` |

## ScrollMode

| Value | Description |
| --- | --- |
| `Off` | Cannot scroll |
| `Auto` | Scroll on overflow, direction follows content |
| `Horizontal` | Horizontal scrolling only |
| `Vertical` | Vertical scrolling only |
| `Both` | Both directions |

## Transition

Window page transition animations:

| Value | Description |
| --- | --- |
| `None` | No animation |
| `SlideLeft` | Slide in from right to left |
| `SlideRight` | Slide in from left to right |
| `SlideUp` | Slide in from bottom to top |
| `SlideDown` | Slide in from top to bottom |
| `Fade` | Fade in/out |

See [API Reference](/en/api-reference/) for full enums.
