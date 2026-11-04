---
title: Layout Widgets
---

# Layout Widgets

| Widget | Arrangement |
| --- | --- |
| [Box](#box) | No arrangement; children position themselves |
| [VBox, HBox](#vbox-and-hbox) | Vertical and horizontal arrangement |
| [FlowBox](#flowbox) | Horizontal arrangement with line wrapping |
| [Spacer](#spacer) | Fill remaining space |
| [BoxLayout](#boxlayout) | Apply box model and Flex layout to any widget |

Props take effect when calling `init(parent)`. Props passed to `init(parent, props)` override constructor attributes. `init` returns the widget itself and supports chaining.

## Box

No arrangement direction; used for stacking, absolute positioning, or as a styled container.

```cpp
Box overlay({.width = 320, .height = 180, .padding = 12});
overlay.init(parent);

Label({.text = "Title"}).init(overlay).align(Anchor::TopLeft);
Button({.text = "Close"}).init(overlay).align(Anchor::TopRight);
```

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `width` | `int` | `HIYUI_AUTO` | Width; auto sizes to content |
| `height` | `int` | `HIYUI_AUTO` | Height; auto sizes to content |
| `bg` | `uint32_t` | `HIYUI_DEFAULT` | Background color |
| `radius` | `int` | `0` | Corner radius |
| `borderWidth` | `int` | `0` | Border width |
| `borderColor` | `uint32_t` | `HIYUI_DEFAULT` | Border color |
| `padding` | `int` | `0` | Inner padding |
| `margin` | `int` | `0` | Outer margin |

## VBox and HBox

`VBox` arranges children vertically; `HBox` arranges them horizontally.

```cpp
VBox profile({.padding = 16, .gap = 12});
profile.init(parent);

Label({.text = "Profile"}).init(profile);

HBox actions({.gap = 8});
actions.init(profile);
Button({.text = "Cancel"}).init(actions);
Button({.text = "Save"}).init(actions);
```

Both have the same Props fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `padding` | `int` | `0` | Inner padding |
| `gap` | `int` | `0` | Gap between children |
| `margin` | `int` | `0` | Outer margin |
| `bg` | `uint32_t` | `HIYUI_DEFAULT` | Background color |
| `radius` | `uint32_t` | `HIYUI_DEFAULT` | Corner radius |
| `align` | `Align` | `Start` | Alignment along arrangement direction |
| `scroll` | `ScrollMode` | `Off` | Scroll mode |

| `Align` Values | Description |
| --- | --- |
| `Start` | Align to start |
| `Center` | Center |
| `End` | Align to end |
| `SpaceBetween` | Edges flush; equal gaps between children |
| `SpaceAround` | Equal gaps on both sides of each child |
| `SpaceEvenly` | All gaps equal |

| `ScrollMode` Values | Description |
| --- | --- |
| `Off` | No scrolling |
| `Auto` | Scroll when content exceeds bounds; direction automatic |
| `Horizontal` | Horizontal scroll only |
| `Vertical` | Vertical scroll only |
| `Both` | Scroll in both directions |

## FlowBox

Horizontal arrangement with line wrapping when content exceeds width.

```cpp
FlowBox cards({.gap = 8, .minChildWidth = 160, .childGrow = true});
cards.init(parent);

Card({.title = "A"}).init(cards);
Card({.title = "B"}).init(cards);
```

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `padding` | `int` | `0` | Inner padding |
| `gap` | `int` | `0` | Gap between children |
| `margin` | `int` | `0` | Outer margin |
| `bg` | `uint32_t` | `HIYUI_DEFAULT` | Background color |
| `radius` | `uint32_t` | `HIYUI_DEFAULT` | Corner radius |
| `align` | `Align` | `Start` | Horizontal alignment within line |
| `crossAlign` | `Align` | `Start` | Vertical alignment between lines |
| `minChildWidth` | `int` | `0` | Minimum child width; `0` for no limit |
| `maxChildWidth` | `int` | `0` | Maximum child width; `0` for no limit |
| `childGrow` | `bool` | `false` | Stretch children to fill remaining line space |
| `scroll` | `ScrollMode` | `Off` | Scroll mode |

`minChildWidth`, `maxChildWidth`, and `childGrow` apply when children are mounted.

## Spacer

Place in `HBox` or `VBox` to fill remaining space.

```cpp
HBox bar({.gap = 8});
bar.init(parent);

Label({.text = "Documentation"}).init(bar);
Spacer().init(bar);
Button({.text = "Save"}).init(bar);
```

## Sizing

| Method | Effect |
| --- | --- |
| `width(HIYUI_AUTO)`, `height(HIYUI_AUTO)` | Size to content |
| `fillWidth()`, `fillHeight()`, `fill()` | Fill parent content area |
| `flex(grow)` | Distribute remaining space in `HBox`, `VBox` by ratio; `0` does not participate |
| `minimumSize(w, h)` | Minimum size; `0` for no limit |
| `maxWidth(w)`, `maxHeight(h)` | Maximum size; `HIYUI_AUTO` to remove limit |

- When minimum exceeds maximum, use minimum.
- Maximum size does not auto-generate scrolling; set `scroll` if needed.
- Container must have definite size in the direction where space is distributed or scrolling is needed.

Content area fills width; edit area capped at 640:

```cpp
VBox content({.padding = 16, .gap = 12, .scroll = ScrollMode::Vertical});
content.init(parent).fill();

VBox editor({.gap = 12});
editor.init(content).fillWidth().maxWidth(640);
```

Switch direction, spacing, or visibility based on parent width using [`layoutRules()`](/en/core/responsive#container-layout-rules). Use [List Detail](/en/widgets/list-detail) for wide-screen dual-pane and narrow-screen single-pane layouts.

## BoxLayout

`boxLayout()` applies width, height, padding, margin, Flex arrangement, wrapping, spacing, overflow, and positioning to any widget, corresponding to CSS box model. [HTML Layout](/en/core/html-layout) uses the same rules internally. This interface does not require HTML or XML build options.

```cpp
#include <hiyui/core/box_layout.h>

Box row;
row.init(parent).boxLayout({
  .width = {BoxUnit::Percent, 100},
  .padding = {{BoxUnit::Pixel, 12}, {BoxUnit::Pixel, 16},
              {BoxUnit::Pixel, 12}, {BoxUnit::Pixel, 16}},
  .flow = BoxFlow::Row,
  .crossAlign = BoxAlign::Center,
  .wrap = true,
  .rowGap = 8,
  .columnGap = 12,
});
```

| Method | Returns | Description |
| --- | --- | --- |
| `boxLayout(BoxLayout)` | `Widget &` | Apply box layout; replaces entirely on next call; retains original settings if config is invalid |
| `clearBoxLayout()` | `Widget &` | Restore layout, size, and overflow before setting; repeated calls have no effect |

- Can be called before `init()`; config is copied.
- Call on UI thread.
- Do not combine with `flow()` or `layoutRules()` on the same widget.
- Automatically re-layouts when children or text change.

### BoxLength

All lengths use `BoxLength`, measured in logical pixels.

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `unit` | `BoxUnit` | `Auto` | `Auto`, `Pixel`, `Percent` (`100` = 100%) |
| `value` | `float` | `0` | Numeric value |
| `offset` | `float` | `0` | Pixels added after conversion; for expressions like `calc(100% - 24px)` |
| `minimum` | `float` | negative infinity | Result lower bound |
| `maximum` | `float` | positive infinity | Result upper bound; when conflicting with lower bound, lower bound takes precedence |

`BoxEdges` is `top`, `right`, `bottom`, `left` in order; each edge is `BoxLength`, default `0px`. Percentages relative to parent content width.

### BoxLayout Fields

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `width`, `height` | `BoxLength` | `Auto` | Auto width fills available; auto height sizes to content |
| `minWidth`, `minHeight` | `BoxLength` | `Auto` | Minimum size |
| `maxWidth`, `maxHeight` | `BoxLength` | `Auto` | Maximum size; `Auto` for no limit |
| `padding` | `BoxEdges` | all `Auto` | `Auto` preserves widget's own padding |
| `margin` | `BoxEdges` | all `0` | Outer margin; can be negative |
| `borderBox` | `bool` | `true` | When `true`, width and height include border and padding |
| `flow` | `BoxFlow` | `Block` | Child arrangement: `Block` stacks vertically, `Row`, `Column` use Flex |
| `reverse` | `bool` | `false` | Reverse arrangement |
| `wrap` | `bool` | `false` | Wrap lines |
| `wrapReverse` | `bool` | `false` | Wrap in reverse |
| `mainAlign` | `BoxAlign` | `Start` | Main axis alignment; corresponds to `justify-content` |
| `crossAlign` | `BoxAlign` | `Stretch` | Cross axis alignment; corresponds to `align-items` |
| `lineAlign` | `BoxAlign` | `Stretch` | Multi-line alignment; corresponds to `align-content` |
| `rowGap`, `columnGap` | `float` | `0` | Row and column gap |
| `grow` | `float` | `0` | Flex grow ratio as flex child |
| `shrink` | `float` | `1` | Flex shrink ratio as flex child |
| `basis` | `BoxLength` | `Auto` | Flex basis size as flex child |
| `basisContent` | `bool` | `false` | Size basis to content; corresponds to `flex-basis: content` |
| `order` | `int` | `0` | Display order as flex child; does not affect focus order |
| `selfAlign` | `BoxAlign` | `Auto` | Override parent `crossAlign` |
| `overflow` | `BoxOverflow` | `Visible` | Overflow handling for both directions |
| `overflowX`, `overflowY` | `BoxOverflow` | `Default` | Direction-specific overflow; `Default` uses `overflow` |
| `position` | `BoxPosition` | `Flow` | `Flow` for normal arrangement; `Relative` for offset from original position; `Absolute` for parent-relative positioning without space allocation |
| `inset` | `BoxEdges` | all `Auto` | Offset for `Relative` and `Absolute` positioning |
| `marginCollapse` | `BoxMarginCollapse` | `Separate` | Vertical margin collapse for `Block` layout only |

Sizes and padding cannot be negative. Absolute values must not exceed `1000000`.

| `BoxAlign` Values | Description |
| --- | --- |
| `Auto` | `selfAlign` only; follows parent |
| `Start`, `End` | Start or end along arrangement direction; reversed when `reverse` is true |
| `PhysicalStart`, `PhysicalEnd` | Fixed to left/top or right/bottom; unchanged by `reverse` |
| `Center` | Center |
| `Stretch` | Stretch |
| `SpaceBetween`, `SpaceAround`, `SpaceEvenly` | Distribute spacing; same as `Align` |

| `BoxOverflow` Values | Description |
| --- | --- |
| `Visible` | No clipping |
| `Hidden` | Clip; no scrolling |
| `Auto` | Scroll when content exceeds bounds |
| `Scroll` | Scrollable; scrollbar always visible |

When one direction is `Visible` and another is not, `Visible` is treated as `Auto`.

### Margin Collapse

`marginCollapse` controls vertical margin collapse in `Block` layout. After collapse, take the largest positive plus smallest negative value: `24` and `18` collapse to `24`; `24` and `-8` collapse to `16`.

| `BoxMarginCollapse` Values | Description |
| --- | --- |
| `Separate` | No collapse; margins add |
| `Siblings` | Collapse between adjacent children; top and bottom margins remain within container |
| `Block` | Like browsers: collapse between parent and child, and within empty children; parent must also set `Block` |

Collapse does not occur when: container has border or padding on one side; height or minimum height set on bottom edge; Flex child; container overflow is not `Visible` with its children.

## Related Pages

- [Responsive Layout](/en/core/responsive)
- [List Detail](/en/widgets/list-detail)
- [Widget](/en/core/widget)
- [Constants and Sentinel Values](/en/core/constants)
