---
title: List Detail
---

# List Detail

`ListDetail` shows list and detail side-by-side on wide screens, one at a time on narrow screens. Components do not rebuild on switch; input and scroll position preserved.

```cpp
#include <hiyui/widget/list_detail.h>

auto page = ListDetail{}(
  ListDetailList{}(Label{.text = "Device List"}),
  ListDetailContent{}(Label{.text = "Device Details"})
);
page.init(parent);
```

`parent` must have definite size. `ListDetail` fills parent by default.

## Props

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `splitMinWidth` | `int` | `720` | Width threshold for side-by-side; must exceed `listWidth + gap` |
| `listWidth` | `int` | `240` | List pane width when side-by-side, positive |
| `gap` | `int` | `12` | Gap between panes when side-by-side, non-negative |
| `animated` | `bool` | `true` | Animate on narrow-screen switch; theme disables animation |

Width from `ListDetail` content area in logical pixels. Invalid Props prevent creation.

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `activePane(pane, notify = Notify::No)` | `ListDetail &` | Switch to list or detail; no-op switching to detail when absent; callable before mount |
| `activePane()` | `ListDetailPane` | Current pane; `List` if unmounted |
| `presentation()` | `ListDetailPresentation` | Current layout; `Single` if unmounted |
| `back()` | `bool` | Switch to list on narrow detail view, return `true`; `false` otherwise |
| `onChange(f, handle = nullptr)` | `ListDetail &` | Pane change callback; `f` accepts `ListDetailPane`, `Event &`, or no params |

| `ListDetailPane` Values | Description |
| --- | --- |
| `List` | List pane |
| `Detail` | Detail pane |

| `ListDetailPresentation` Values | Description |
| --- | --- |
| `Single` | Narrow; show current pane |
| `Split` | Wide; show both; list is `listWidth`, detail fills remainder |

- `onChange()` fires only on pane switch. Width-driven transitions do not fire.
- `Notify::Yes` fires only on actual change.
- `back()` switches pane only; does not handle history or drafts.

## Panes

| Widget | Description |
| --- | --- |
| `ListDetailList` | List pane; no Props |
| `ListDetailContent` | Detail pane; no Props |

- Both must be direct `ListDetail` children; one of each maximum. `init()` fails if parent not `ListDetail` or pane exists.
- One pane fills container.
- Deleting detail auto-reverts to `List`. Deleting list keeps detail.
- Entering pane restores focus to last-focused child.

## Example

Each pane holds scrollable `VBox`; buttons switch:

```cpp
ListDetail page({.splitMinWidth = 560, .listWidth = 224, .gap = 16});
const auto panes = page.ref();
page(
  ListDetailList{}(
    VBox{.gap = 8, .scroll = ScrollMode::Vertical}(
      Button{.text = "View Device"}.onClick([panes] {
        if (panes) panes->activePane(ListDetailPane::Detail);
      })
    ).fill()
  ),
  ListDetailContent{}(
    VBox{.gap = 8, .scroll = ScrollMode::Vertical}(
      Label{.text = "Device Details"},
      Button{.text = "Back to List"}.onClick([panes] {
        if (panes) panes->back();
      })
    ).fill()
  )
);
page.init(parent);
```

Callbacks capture `panes` by value; local scope exit does not invalidate.

Window-level back button calls `Window::requestBack()`; closes overlays first, then calls `back()` on current `ListDetail`, see [Back Request](/en/window/multi-window#back-request).

## Related Pages

- [Layout](/en/widgets/layout)
- [Responsive Layout](/en/core/responsive)
- [Cross-Platform Tasks and Layout](/en/guide/cross-platform)
