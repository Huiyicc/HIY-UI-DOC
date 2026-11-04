---
title: Desktop Scrolling
---

# Desktop Scrolling

Desktop scrolling uses mouse wheel to scroll, with floating scrollbars that auto-hide when idle.

```cpp
VBox list({.scroll = ScrollMode::Vertical});
list.init(parent).height(420);
```

Content can scroll when exceeding container size.

| `ScrollMode` Value | Description |
| --- | --- |
| `Off` | No scrolling |
| `Auto` | Auto-select direction based on content |
| `Horizontal` | Horizontal scrolling |
| `Vertical` | Vertical scrolling |
| `Both` | Both directions |

VBox, HBox, FlowBox, Input, Table, Tree, Tabs and similar components have built-in desktop scrolling. When containers nest, scrolling applies to the innermost scrollable container under the mouse.

## Custom widgets

Custom drawable scrollable widgets can use functions in `<hiyui/core/scroll_utils.h>`, typically called in `init()`:

| Function | Description |
| --- | --- |
| `enablePcScroll(obj)` | Enable mouse wheel scrolling and floating scrollbar |
| `updatePcScrollDir(obj)` | Call after changing scroll direction, updates scrollbar |
| `applyScrollbarStyle(obj)` | Apply floating scrollbar style only, without enabling wheel scroll |
| `findScrollableAtPoint(parent, p)` | Return deepest scrollable object at coordinates `p` |
| `blockPointerDragScroll(obj)` | Disable pointer drag scrolling, desktop only |

Scroll state auto-releases when object is deleted.

## Related Pages

- [Layout · Scrolling](/en/widgets/layout)
- [Custom Drawing](/en/widgets/custom-drawing)
