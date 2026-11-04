---
title: Responsive Layout
---

# Responsive Layout

Switch layouts based on parent container size, query available window area and input methods, and toggle navigation between wide and narrow screens.

```cpp
const LayoutRule rules[] = {
  {.minWidth = 320, .values = {.fields = LayoutField::Flow, .flow = FlexFlow::Row}},
};
actions.init(parent).fillWidth().layoutRules({
  .base = {.fields = LayoutField::Flow, .flow = FlexFlow::Column},
  .rules = rules,
  .count = 1,
});
```

When parent container content width is below 320, arrange vertically; at 320 and above, arrange horizontally.

| Requirement | Use | Header |
| --- | --- | --- |
| Change direction, gap, size, visibility based on parent container size | `layoutRules()` | `<hiyui/core/layout_rules.h>` |
| Read content size, window available area, input method | `layoutEnvironment()`、`onEnvironmentChange()` | `<hiyui/core/responsive.h>` |
| Only need to check wide or narrow | `viewportMetrics()` | `<hiyui/core/responsive.h>` |
| Docked navigation on wide screen, drawer on narrow screen | `WindowFrame` | `<hiyui/widget/window_frame.h>` |

## Container Layout Rules

| Method | Returns | Description |
| --- | --- | --- |
| `layoutRules(rules)` | `Widget &` | Match based on direct parent container size; follow new parent when container changes |
| `layoutRules(host, rules)` | `Widget &` | Match based on specified ancestor size; cannot be self, descendant, or destroyed component |
| `clearLayoutRules()` | `Widget &` | Remove rules; fields controlled by rules revert to `base` values; repeated calls have no effect |

Matching process:

1. Start from `base`.
2. Check each rule in array order; apply rules where both width and height conditions match to mark their fields.
3. Re-match when size changes.

### Usage Rules

- Size is taken from parent container content area, in logical pixels, excluding borders and padding.
- Parent container width and height must be determined by outer layout or fixed size, cannot depend on child components controlled by rules to expand.
- Each component retains only one rule set; calling again replaces old rules.
- The `rules` array is copied at call time; can be released after calling. Can be called before mounting.
- When configuration is invalid, keep original rules. Invalid cases: unknown field bit, invalid enum or numeric value, negative lower bound, upper bound less than lower bound when limited.
- Components don't rebuild on switch; input content and focus are preserved. Hidden subtrees don't respond to clicks and don't participate in focus switching.
- After theme and DPI changes, rules continue to apply; lengths update with scaling.
- After manually setting a field with `width()`、`padding()` etc., rules no longer control that field. Clearing or replacing rules afterward won't revert this field.

### LayoutRules

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `base` | `LayoutValues` | `{}` | Initial value; `base.fields` determines which fields rules can control |
| `rules` | `const LayoutRule *` | `nullptr` | Rule array |
| `count` | `size_t` | `0` | Rule count; when `0`, only apply `base` |

Default value `{}` is equivalent to clearing rules.

### LayoutRule

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `minWidth` | `int` | `0` | Width lower bound, inclusive |
| `maxWidth` | `int` | `HIYUI_AUTO` | Width upper bound, exclusive; `HIYUI_AUTO` means unlimited |
| `minHeight` | `int` | `0` | Height lower bound, inclusive |
| `maxHeight` | `int` | `HIYUI_AUTO` | Height upper bound, exclusive; `HIYUI_AUTO` means unlimited |
| `values` | `LayoutValues` | `{}` | Values to apply when matched; `values.fields` must be subset of `base.fields` |

When upper and lower bounds are equal, the rule never matches.

### LayoutValues

Only fields marked in `fields` take effect; other fields are ignored.

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `fields` | `LayoutField` | `None` | Fields to control, combine with `\|` |
| `flow` | `FlexFlow` | `Row` | Arrangement direction |
| `gap` | `int` | `0` | Gap between children |
| `paddingX` | `int` | `0` | Left and right padding |
| `paddingY` | `int` | `0` | Top and bottom padding |
| `width` | `LayoutLength` | `{}` | Width |
| `height` | `LayoutLength` | `{}` | Height |
| `minWidth` | `int` | `0` | Minimum width |
| `minHeight` | `int` | `0` | Minimum height |
| `maxWidth` | `int` | `HIYUI_AUTO` | Maximum width; `HIYUI_AUTO` means unlimited |
| `maxHeight` | `int` | `HIYUI_AUTO` | Maximum height; `HIYUI_AUTO` means unlimited |
| `flex` | `int` | `0` | Ratio for allocating remaining space, `0`–`255` |
| `hidden` | `bool` | `false` | Hide component and its children |

All lengths are in logical pixels and cannot be negative. When minimum size exceeds maximum size, layout uses minimum size. Scrollbars don't appear automatically when content exceeds parent; set parent as scroll container when scrolling is needed.

Values of `LayoutField` correspond one-to-one with table fields: `Flow`、`Gap`、`PaddingX`、`PaddingY`、`Width`、`Height`、`MinWidth`、`MinHeight`、`MaxWidth`、`MaxHeight`、`Flex`、`Hidden`, `None` means control no fields.

### LayoutLength

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `kind` | `LayoutLengthKind` | `Content` | Length type |
| `value` | `int` | `0` | Numeric value |

| `LayoutLengthKind` Value | Description |
| --- | --- |
| `Content` | Calculate by content, ignore `value` |
| `Logical` | `value` is logical pixels |
| `Percent` | `value` is percentage of parent container content area, `0`–`100` |

## Environment Query

`layoutEnvironment(widget)` returns the component's current content size, scale, input method, and window area.

```cpp
LayoutEnvironment env = layoutEnvironment(panel);
if (env.valid && env.contentWidth < 480) compact();
```

- Returns result of last layout; calling doesn't trigger layout. Call `widget.updateLayout()` first for latest value.
- When component not mounted or destroyed, returns default value; `valid` is `false` then.
- Call only on UI thread.

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `valid` | `bool` | `false` | Whether query is valid |
| `contentWidth` | `int` | `0` | Content width, logical pixels, excluding borders and padding |
| `contentHeight` | `int` | `0` | Content height, logical pixels, excluding borders and padding |
| `scale` | `float` | `1.0f` | Logical to physical pixel ratio |
| `input` | `InputCapabilities` | `{}` | Input methods |
| `window` | `WindowArea` | `{}` | Window area |

Nested containers arrange by `contentWidth` and `contentHeight`; don't use window width.

### Window Area

Rectangles in `WindowArea` use the window client area top-left as origin, in logical pixels. Before using with child containers, convert to child container's own coordinates.

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `valid` | `bool` | `false` | Whether window found |
| `safeArea` | `LogicalRect` | `{}` | Area not covered by window decorations and system reserved areas; inscribed rectangle on round screens |
| `availableArea` | `LogicalRect` | `{}` | Maximum rectangle in safe area after removing keyboard obstruction |
| `keyboardArea` | `LogicalRect` | `{}` | Area covered by keyboard |
| `safeAreaKnown` | `bool` | `false` | Whether platform reported safe area |
| `keyboardAreaKnown` | `bool` | `false` | Whether platform reported keyboard area; `true` with empty area means keyboard closed |
| `shape` | `DisplayShape` | `Unknown` | Screen shape: `Unknown`、`Rectangle`、`Circle` |

- `LogicalRect` contains `x`、`y`、`width`、`height`, all default to `0`; width or height of `0` means empty area.
- When keyboard area unknown, `availableArea` equals `safeArea`.
- Unknown doesn't mean no obstruction; can't assume obstruction already avoided.
- Library doesn't automatically apply `availableArea` to normal containers.

### Input Methods

Multiple input methods in `InputCapabilities` can be available simultaneously.

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `pointer` | `CapabilityState` | `Unknown` | Precise pointer like mouse, excluding mouse simulating touch |
| `touch` | `CapabilityState` | `Unknown` | Touch screen |
| `keyboard` | `CapabilityState` | `Unknown` | Keyboard, including screen keyboard |
| `encoder` | `CapabilityState` | `Unknown` | Encoder (knob) |

| `CapabilityState` Value | Description |
| --- | --- |
| `Unknown` | Platform didn't report |
| `Unavailable` | No such input method |
| `Available` | Can use |

`Unknown` can't be treated as `Unavailable`. Don't remove the only operation entry just because some input method is unknown.

| Platform | Reports |
| --- | --- |
| SDL desktop、Android | Safe area and connected input devices; unused touch screen is `Unknown` |
| Linux FBDEV | Keys and encoder; can't distinguish mouse from touch when both are `Unknown` |
| Browser and others | Unreported fields are `Unknown`; content size can be queried normally |

### Environment Notification

```cpp
panel.onEnvironmentChange([](const LayoutEnvironment &env) {
  updateColumns(env.contentWidth);
});
```

- Fires once after first layout, then when size, DPI, window area, input method, or owner window changes. Doesn't fire when environment equals last time.
- Callback can receive `const LayoutEnvironment &` or no parameters. `env` becomes invalid after callback returns; copy if needed to retain.
- Can subscribe before mounting. Subscription updates when component changes parent container.
- Repeated calls append callbacks; auto-unbound when component destroyed.
- Pass `EventHandle *` as second parameter to get unbind handle. Handle won't auto-unbind on destruction; use `ScopedEventHandle` for auto-unbind when leaving scope.
- Can unbind in callback or destroy component.

## viewportMetrics

Use when only checking wide or narrow screen.

```cpp
ViewportMetrics m = viewportMetrics(page, {.wideMinWidth = 840});
bool wide = m.widthClass == LayoutWidthClass::Wide;
```

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `width` | `int` | `0` | Component width, logical pixels, including borders and padding |
| `height` | `int` | `0` | Component height, logical pixels, including borders and padding |
| `widthClass` | `LayoutWidthClass` | `Narrow` | `Narrow` if width below `wideMinWidth`, otherwise `Wide` |

`LayoutBreakpoints::wideMinWidth` defaults to `720`, must be greater than `0`. Returns `Narrow` with width and height `0` when component invalid.

## WindowFrame

Window frame contains header, navigation, and content areas. On wide screen, navigation docks to one side; on narrow screen, navigation becomes drawer.

```cpp
WindowFrame frame({.navigationWidth = 220});
frame.init(window);

FrameHeader header;
header.init(frame);
FrameNavigationToggle toggle;
toggle.init(header);

FrameNavigation navigation;
navigation.init(frame);
FrameContent content;
content.init(frame);
```

- Create `FrameHeader`、`FrameNavigation`、`FrameContent` at most once each; must be direct children of frame.
- Wide/narrow switch only moves areas and changes navigation display; components in areas are preserved.
- Wide screen determined by frame's own content width.
- `FrameNavigationToggle` must be inside frame; only shows when navigation is drawer; opens or closes drawer on click.
- When drawer open, window back operation closes drawer first, doesn't trigger page back. See [Back Request](/en/core/event-system#back-request).

### Props

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `wideMinWidth` | `int` | `720` | Use wide layout when content width reaches this, must be greater than `0` |
| `narrowNavigation` | `FrameNavigationPresentation` | `Drawer` | Navigation display on narrow screen |
| `wideNavigation` | `FrameNavigationPresentation` | `Docked` | Navigation display on wide screen |
| `navigationEdge` | `FrameNavigationEdge` | `Left` | Navigation on left or right: `Left`、`Right` |
| `navigationWidth` | `int` | `196` | Docked navigation width; `HIYUI_AUTO` means fit content |
| `drawerWidth` | `int` | `320` | Maximum drawer width |
| `drawerMaxWidthPercent` | `int` | `82` | Drawer width at most this percentage of frame width |
| `scrimOpacity` | `uint8_t` | `112` | Opacity of scrim behind drawer |
| `animated` | `bool` | `true` | Play animation when opening/closing drawer |
| `dockedNavigationFullHeight` | `bool` | `false` | Docked navigation full height, extending to header position |

| `FrameNavigationPresentation` Value | Description |
| --- | --- |
| `Docked` | Dock to one side, content area uses remaining width |
| `Drawer` | Slide from edge, scrim shows behind |
| `Hidden` | Hide navigation |

`FrameNavigationToggle` Props:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `iconCodepoint` | `uint32_t` | `0` | Icon; `0` uses `HIYUI_ICON_MENU` |
| `iconSize` | `uint32_t` | `20` | Icon size |
| `size` | `int` | `40` | Button size |
| `bg` | `uint32_t` | `HIYUI_DEFAULT` | Background color |
| `textColor` | `uint32_t` | `HIYUI_DEFAULT` | Icon color |

### Methods

| Method | Returns | Description |
| --- | --- | --- |
| `widthClass()` | `LayoutWidthClass` | Current wide or narrow screen |
| `openNavigation()` | `WindowFrame &` | Open drawer |
| `closeNavigation()` | `WindowFrame &` | Close drawer |
| `toggleNavigation()` | `WindowFrame &` | Toggle drawer state |
| `navigationOpen()` | `bool` | `true` when drawer open or opening |

When navigation not drawer, last three methods do nothing; `navigationOpen()` returns `false`.

## Related Pages

- [Cross-Platform Tasks and Layout](/en/guide/cross-platform)
- [Layout](/en/widgets/layout)
- [List-Detail](/en/widgets/list-detail)
- [Widget](/en/core/widget)
- [Constants and Sentinel Values](/en/core/constants)
