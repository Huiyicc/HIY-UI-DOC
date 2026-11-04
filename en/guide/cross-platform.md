---
title: Cross-Platform Tasks & Layout
---

# Cross-Platform Tasks & Layout

The same page arranges differently on wide, narrow, and small-screen devices, while business logic stays in one place.

## Choose the Right Tool

| Scenario | Use |
| --- | --- |
| Change direction, spacing, size, visibility when container resizes | [`layoutRules()`](/en/core/responsive#container-layout-rules) |
| Wide screen shows list and details side-by-side, narrow screen shows one at a time | [`ListDetail`](/en/widgets/list-detail) |
| Wide screen has nav fixed on left, narrow screen uses drawer | [`WindowFrame`](/en/core/responsive#windowframe) |
| Adjust layout by input method or keyboard obstruction | [`layoutEnvironment()`, `onEnvironmentChange()`](/en/core/responsive#environment-query) |
| Small screen like watch shows only some features | App mounts a simplified widget set, reuses same business functions |

## Example

Buttons arrange horizontally with wrap when parent is 320 wide, otherwise vertical:

```cpp
const LayoutRule rules[] = {
  {.minWidth = 320, .values = {.fields = LayoutField::Flow, .flow = FlexFlow::RowWrap}},
};

auto actions = VBox{.gap = 8}(
  Button({.text = "Save"}).minimumSize(0, 44),
  Button({.text = "Cancel"}).minimumSize(0, 44)
);
actions.init(parent).fillWidth().layoutRules({
  .base = {.fields = LayoutField::Flow, .flow = FlexFlow::Column},
  .rules = rules,
  .count = 1,
});
```

`rules` is copied during the call and can be freed afterward.

## Key Points

- **Breakpoints are based on parent**: Width is from parent's content area in logical pixels. Parent dimensions must be set by outer layout, not by controlled children.
- **Widgets stay across layout switches**: Rule changes and `ListDetail` width/narrow switches do not rebuild. Input state and scroll position are kept. Widgets hidden with `hidden` also keep state.
- **State belongs outside widgets**: Selected items, drafts go in page controller or app state. Access widgets in callbacks via `Ref<T>`.
- **Narrow screen does not auto-remove features**: Mount a simplified widget explicitly when needed.
- **Input capability may be unknown**: `CapabilityState` has `Unknown`, `Unavailable`, `Available`. `Unknown` means the platform did not report; don't treat it as unavailable. Always place primary actions in visible buttons.
- **Usable area needs manual handling**: `WindowArea.availableArea` is the part of the window not blocked by keyboard etc. The library does not auto-apply it to normal containers.
- **Back action**: In-app back buttons call `Window::requestBack()`. Unsaved prompts are handled by the app.

## Example in Gallery

The gallery's "Layout → Local Device Control" is the full page, and "Layout → Local Device Switches" is simplified with only switches. Both pages share the same business logic.

Open the simplified version in a 240×240 window:

```powershell
.\demo_component_gallery.exe --compact-device 101
```

Source code is in `test/demo/component_gallery/pages/demo_adaptive_layout.cpp`.

## Related Pages

- [Responsive Layout](/en/core/responsive)
- [Layout Widgets](/en/widgets/layout)
- [List Detail](/en/widgets/list-detail)
- [Multi-Window · Back Request](/en/window/multi-window#back-request)
