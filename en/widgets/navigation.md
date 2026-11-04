---
title: Navigation Widgets
---

# Navigation Widgets

| Widget | Purpose |
| --- | --- |
| [Menu](#menu) | Side menu, supports nesting and collapse |
| [MenuBar](#menubar) | Desktop top menu bar |
| [Tabs](#tabs) | Tab bar with content panels |
| [TabsEx](#tabsex) | Session tab bar, closable, renamable, draggable |
| [Pagination](#pagination) | Page numbers |
| [Segmented](#segmented) | Segmented single selection |

Examples below use `parent` as a mounted parent widget. Sizes are logical pixels, colors are `0xRRGGBB`, `HIYUI_DEFAULT` follows theme. See [Constants and Sentinel Values](/en/core/constants).

## Common Rules

- Methods with `Notify` parameter default `Notify::No`; do not trigger `onChange()`. Pass `Notify::Yes` to trigger only when value actually changes.
- User clicks always trigger `onChange()`.
- Event methods can be called multiple times; callbacks append. Pass `EventHandle *` to get unbind handle. Auto-unbound when component is deleted.
- `itemText(index, const char *)` updates text and removes translation binding; `itemText(index, LocalizedText)` binds translation and keeps selection on language switch.
- Replacing entire list (`items()`) clears translation bindings on old entries.

## Menu

Side menu supporting nesting, grouping, and three width modes.

```cpp
#include <hiyui/widget/menu.h>

Menu menu({.width = 200, .height = 360});
menu.init(parent);
menu.items({{.text = "Overview"}, {.text = "Tasks"},
            {.text = "Settings", .children = {{.text = "General"}, {.text = "Network"}}}});
```

### Props

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `width` | `int` | `180` | Width in Wide mode |
| `height` | `int` | `HIYUI_AUTO` | Height; auto adapts to content |
| `itemHeight` | `int` | `40` | Row height |
| `selectedIndex` | `int` | `0` | Initial selected leaf index |
| `indentPerLevel` | `int` | `16` | Indent per child level |
| `accordion` | `bool` | `true` | Collapse siblings when one expands |
| `iconFillOnSelected` | `bool` | `true` | Selected item font icon uses fill style |
| `bg` | `uint32_t` | `HIYUI_DEFAULT` | Background color |
| `activeColor` | `uint32_t` | `HIYUI_DEFAULT` | Selected item background color |
| `activeTextColor` | `uint32_t` | `HIYUI_DEFAULT` | Selected item text color |
| `hoverColor` | `uint32_t` | `HIYUI_DEFAULT` | Hover background color |
| `textColor` | `uint32_t` | `HIYUI_DEFAULT` | Unselected item text color |
| `fontSize` | `int` | `0` | `0` uses theme font size |
| `iconSize` | `int` | `20` | Icon size |
| `padding` | `int` | `8` | Inner padding |
| `mode` | `MenuMode` | `Wide` | Initial display mode |
| `collapsedWidth` | `int` | `56` | Width in NarrowIcon mode |
| `narrowIconTextWidth` | `int` | `88` | Width in NarrowIconText mode |
| `showToggleBtn` | `bool` | `true` | Show mode toggle button |
| `toggleBtnPos` | `ToggleBtnPos` | `Bottom` | Toggle button position: `Bottom`, `Top`, `None` |
| `toggleIcon` | `uint32_t` | `0` | Not effective in current version; always shows default arrow |

### MenuItem

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `text` | `const char *` | `nullptr` | Text |
| `iconSrc` | `const void *` | `nullptr` | Image icon |
| `iconCodepoint` | `uint32_t` | `0` | Font icon; overrides `iconSrc` when non-zero |
| `iconStyle` | `FontIconStyle` | `{}` | Font icon style |
| `separator` | `bool` | `false` | Acts as separator |
| `groupTag` | `const char *` | `nullptr` | Group title above separator; only effective on separator |
| `expanded` | `bool` | `false` | Parent initial expanded state |
| `data` | `int` | `0` | Application data |
| `children` | `std::vector<MenuItem>` | `{}` | Child items; non-empty makes parent expandable |

| `MenuMode` Value | Description |
| --- | --- |
| `Wide` | Icon left, text right; children expand inside menu |
| `NarrowIcon` | Icons only; children popup on hover |
| `NarrowIconText` | Icon above text; children popup on hover |

### Two Index Types

| Index | Range | Methods |
| --- | --- | --- |
| Leaf | Only selectable leaf nodes | `selectedIndex()`, `itemData()`, `onChange()` |
| Node | All items in preorder traversal | `expandItem()`, `itemText()`, `onExpand()` |

In example above, "Settings" node index is `2`; "General" leaf index is `2`, node index is `3`.

### Methods

| Method | Returns | Description |
| --- | --- | --- |
| `items(list, notify)` | `Menu &` | Replace entire menu; keep selection if leaf index still valid, else no selection |
| `selectedIndex(leaf, notify)` | `Menu &` | Select leaf node; `HIYUI_NO_SELECTION` clears, out of range no-op |
| `selectedIndex()` | `int` | Current leaf index; `HIYUI_NO_SELECTION` if none |
| `itemData(leaf)` | `int` | Leaf node's `data`; returns `0` if out of range |
| `expandItem(node, expanded = true)` | `Menu &` | Expand or collapse parent |
| `collapseAll()` | `Menu &` | Collapse all parents |
| `mode(MenuMode)` / `mode()` | `Menu &` / `MenuMode` | Set or get display mode |
| `collapsed(bool)` | `Menu &` | `true` switches to `NarrowIcon`, `false` switches to `Wide` |
| `isCollapsed()` | `bool` | Returns `true` for both narrow modes |
| `itemText(node, text)` | `Menu &` | Update text; out of range no-op, `nullptr` shows empty |
| `onChange(f)` | `Menu &` | `f(int leaf)` when selected item changes |
| `onActivate(f)` | `Menu &` | Fired on leaf click; repeated click on current item also fires |
| `onExpand(f)` | `Menu &` | `f(int node, bool expanded)` |
| `onCollapse(f)` | `Menu &` | Display mode switch; parameter is narrow mode flag |

After `items()` call, old menu row `Ref` immediately invalid.

## MenuBar

Desktop top menu bar. Available only in SDL desktop builds.

```cpp
#include <hiyui/widget/menu_bar.h>

MenuBar bar;
bar.init(parent);
bar.items({{.text = "File", .children = {{.text = "Open"}, {.text = "Save"}}}});
```

### Props

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `height` | `int` | `36` | Height |
| `bg` | `uint32_t` | `HIYUI_DEFAULT` | Background color |
| `textColor` | `uint32_t` | `HIYUI_DEFAULT` | Text color |
| `hoverColor` | `uint32_t` | `HIYUI_DEFAULT` | Top-level item hover color |
| `activeColor` | `uint32_t` | `HIYUI_DEFAULT` | Top-level item background color when dropdown opens |
| `fontSize` | `int` | `0` | `0` uses theme font size |
| `itemPaddingX` | `int` | `12` | Top-level item horizontal padding |
| `popupMode` | `PopupMode` | `Inline` | `Inline` popups inside window; `Window` uses independent system window, falls back to `Inline` if creation fails |

### MenuBarItem

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `text` | `const char *` | `nullptr` | Top-level item text |
| `iconCodepoint` | `uint32_t` | `0` | Font icon; `0` hides |
| `iconStyle` | `FontIconStyle` | `{}` | Font icon style |
| `disabled` | `bool` | `false` | Disabled; click does not open dropdown |
| `children` | `std::vector<ContextMenuItem>` | `{}` | Dropdown menu items |
| `localizedText` | `std::optional<LocalizedText>` | `{}` | When set, replaces `text` and switches with language |

### Methods

| Method | Returns | Description |
| --- | --- | --- |
| `items(list)` | `MenuBar &` | Replace all menus; empty list clears |
| `palette(MenuBarPalette)` | `MenuBar &` | Change colors, keep menus and shortcuts; can call before mount |

`MenuBarPalette` fields are `bg`, `textColor`, `hoverColor`, `activeColor`, `activeTextColor`, `disabledTextColor`, all default `HIYUI_DEFAULT`.

Dropdown items respond through `ContextMenuItem::action` and register shortcuts via `accelerator`. Replacing or deleting menu auto-unregisters old shortcuts.

## Tabs

Tab bar with content panels at four positions.

```cpp
#include <hiyui/widget/tabs.h>

Tabs tabs({.width = 600, .height = 360});
tabs.init(parent);
tabs.items({{.text = "General"}, {.text = "Network"}});
tabs.tabPanel(0, [](Widget &panel) {
  Label({.text = "General Settings"}).init(panel);
});
```

### Props

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `activeIndex` | `int` | `0` | Initial active tab |
| `position` | `TabPosition` | `Top` | Tab bar position: `Top`, `Bottom`, `Left`, `Right` |
| `tabBarHeight` | `int` | `44` | Tab bar height; width when on left/right |
| `width` | `int` | `HIYUI_AUTO` | Auto fills parent |
| `height` | `int` | `HIYUI_AUTO` | Auto adapts to content |
| `activeColor` | `uint32_t` | `HIYUI_DEFAULT` | Active tab color, theme Primary default |
| `inactiveColor` | `uint32_t` | `HIYUI_DEFAULT` | Inactive tab color, theme TextSecondary default |
| `bg` | `uint32_t` | `HIYUI_DEFAULT` | Background color |
| `fontSize` | `int` | `0` | `0` uses theme font size |
| `maxVisibleTabs` | `int` | `0` | `0` determine overflow by width; positive shows scroll entry when exceeds count |

### TabItem

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `text` | `const char *` | `nullptr` | Text, copied when set |
| `iconCodepoint` | `uint32_t` | `0` | Font icon |
| `iconSrc` | `const void *` | `nullptr` | Image icon |
| `iconStyle` | `FontIconStyle` | `{}` | Font icon style |
| `data` | `int` | `0` | Application data |

### Methods

| Method | Returns | Description |
| --- | --- | --- |
| `items(list, notify)` | `Tabs &` | Replace all tabs; old panels and content destroyed |
| `appendItems(list, notify)` | `Tabs &` | Append tabs; keep existing panels |
| `activeIndex(i, notify)` | `Tabs &` | Switch tab; out of range no-op |
| `activeIndex()` | `int` | Current index; `HIYUI_NO_SELECTION` if no tabs |
| `position(TabPosition)` | `Tabs &` | Change tab bar position at runtime |
| `tabPanel(i, builder)` | `Tabs &` | Fill page `i` with `builder(Widget &panel)`; out of range no-op |
| `itemData(i)` | `int` | Application data; returns `0` if out of range |
| `itemText(i, text)` | `Tabs &` | Update tab text |
| `activeColor(ThemeRole)`, `inactiveColor(ThemeRole)` | `Tabs &` | Bind colors to theme roles |
| `onChange(f)` | `Tabs &` | `f(int index)` |

Scrolling content page updates active tab and indicator synchronously.

## TabsEx

Session tab bar for terminals, remote connections, and multi-session scenarios. Content area managed by application.

```cpp
#include <hiyui/widget/tabs_ex.h>

TabsEx tabs;
tabs.init(parent);
tabs.items({{.title = "Local", .host = "127.0.0.1"}, {.host = "192.168.1.10"}});
tabs.connectionState(0, TabConnectionState::Connected);
```

### Props

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `activeIndex` | `int` | `0` | Initial active tab |
| `width` | `int` | `HIYUI_AUTO` | Auto fills parent |
| `height` | `int` | `36` | Height |
| `fontSize` | `int` | `0` | `0` uses theme font size |
| `bg` | `uint32_t` | `HIYUI_DEFAULT` | Background color |
| `activeBg` | `uint32_t` | `HIYUI_DEFAULT` | Active tab background color |
| `indicatorColor` | `uint32_t` | `HIYUI_DEFAULT` | Indicator color, theme Primary default |
| `indicatorSide` | `TabIndicatorSide` | `Bottom` | Indicator position: `Bottom`, `Top` |
| `animated` | `bool` | `true` | Indicator and scroll animation; also closes when theme disables animation |

### TabsExItem

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `title` | `const char *` | `nullptr` | Title; shows `host` when empty |
| `host` | `const char *` | `nullptr` | Host name or IP |
| `iconCodepoint` | `uint32_t` | `0` | Font icon; overrides `iconSrc` when non-zero |
| `iconSrc` | `const void *` | `nullptr` | Image icon; path is copied, descriptor must stay valid while item exists |
| `iconStyle` | `FontIconStyle` | `{}` | Font icon style |
| `connection` | `TabConnectionState` | `Disconnected` | `Connected`, `Disconnected`, `Error`, `Connecting` |
| `showStatus` | `bool` | `true` | Show status dot |
| `closable` | `bool` | `true` | Can close; close button shows on hover or active |
| `pinned` | `bool` | `false` | Pin to left group |
| `disabled` | `bool` | `false` | Cannot activate and drag |
| `data` | `int` | `0` | Application data |

### Methods

| Method | Returns | Description |
| --- | --- | --- |
| `items(list, notify)` | `TabsEx &` | Replace all tabs; also accepts title list `{"a", "b"}` |
| `append(item, notify)` | `TabsEx &` | Append to its group end |
| `removeTab(i, notify)` | `TabsEx &` | Delete tab; out of range no-op |
| `activeIndex(i, notify)` / `activeIndex()` | `TabsEx &` / `int` | Set or get active; disabled and out of range no-op; `HIYUI_NO_SELECTION` if no selectable |
| `scrollToTab(i)` | `TabsEx &` | Scroll to tab |
| `itemCount()` | `int` | Tab count |
| `itemData(i)` | `int` | Application data; returns `0` if out of range |
| `tabTitle(i)` | `std::string` | Currently displayed title; empty if out of range |
| `connectionState(i, state)` | `TabsEx &` | Update connection state |
| `closable(i, bool)` | `TabsEx &` | Set closable |
| `pinned(i, bool = true, notify)` / `isPinned(i)` | `TabsEx &` / `bool` | Set or query pin state |
| `rename(i, title)` | `TabsEx &` | Change title; `nullptr` or empty restores `host` display |

### Events

| Method | Trigger |
| --- | --- |
| `onChange(f)` | Active item changes |
| `onCloseRequest(f)` | Close button clicked. Component does not auto-delete tab; app cleans up session then calls `removeTab()` |
| `onNewRequest(f)` | New button clicked; `index` is `HIYUI_NO_SELECTION` |
| `onRightClick(f)` | Right click tab |
| `onRename(f)` | Double-click title edit, Enter submits; Esc or blur cancels |
| `onReorder(f)` | Drag reorder completed |

Callbacks can take no args, `int index`, or `const TabsExEvent &`:

| Field | Description |
| --- | --- |
| `type` | Event type |
| `index` | Current tab index |
| `previousIndex` | Index before active change or drag start |
| `data` | Tab's `data` |
| `text` | Current title, valid only in callback; copy to save |
| `pinned` | Is pinned |

Pinned tabs sort before normal tabs; drag moves within same group. Pinning, delete, reorder all change indices; use `data` to track sessions more reliably.

## Pagination

Page numbers start at `1`. Width reduction auto-hides pages.

```cpp
#include <hiyui/widget/pagination.h>

Pagination pagination({.total = 500, .pageSize = 10});
pagination.init(parent).fillWidth();
```

### Props

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `total` | `int` | `0` | Total records |
| `current` | `int` | `1` | Initial page number |
| `pageSize` | `int` | `10` | Records per page |
| `width` | `int` | `HIYUI_AUTO` | Auto sizes to content |
| `activeColor` | `uint32_t` | `HIYUI_DEFAULT` | Current page color, theme Primary default |
| `textColor` | `uint32_t` | `HIYUI_DEFAULT` | Page number text color |
| `fontSize` | `int` | `0` | `0` uses theme font size |
| `buttonSize` | `int` | `32` | Page button size |

### Methods

| Method | Returns | Description |
| --- | --- | --- |
| `currentPage(page, notify)` | `Pagination &` | Jump to page; out of range no-op |
| `currentPage()` | `int` | Current page number |
| `totalPages()` | `int` | Total pages, at least `1` |
| `activeColor(ThemeRole)`, `textColor(ThemeRole)` | `Pagination &` | Bind colors to theme roles |
| `onChange(f)` | `Pagination &` | `f(int page)` |

When `total` or `pageSize` <= `0`, shows one page. At most 5 pages visible, current centered.

## Segmented

Segmented single selection with thumb below selected item.

```cpp
#include <hiyui/widget/segmented.h>

Segmented segmented({.selectedIndex = 1});
segmented.init(parent);
segmented.items({"Day", "Week", "Month"});
```

### Props

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `selectedIndex` | `int` | `0` | Initial selected item |
| `size` | `SegmentedSize` | `Medium` | Size preset |
| `display` | `SegmentedDisplay` | `IconAndText` | `IconAndText` shows text and icon; `IconOnly` shows icon grid, items without icon show text |
| `width` | `int` | `HIYUI_AUTO` | Auto fills parent |
| `height` | `int` | `HIYUI_AUTO` | Auto determined by `size` |
| `activeColor` | `uint32_t` | `HIYUI_DEFAULT` | Selected item text color |
| `activeBg` | `uint32_t` | `HIYUI_DEFAULT` | Thumb color |
| `bg` | `uint32_t` | `HIYUI_DEFAULT` | Background color |
| `textColor` | `uint32_t` | `HIYUI_DEFAULT` | Unselected item text color |
| `fontSize` | `int` | `0` | `0` determined by `size` |
| `radius` | `int` | `HIYUI_NONE_INT` | Determined by `size` when unset |
| `animated` | `bool` | `true` | Thumb animation; also closes when theme disables animation |

| `SegmentedSize` Value | Height | Font Size | Radius |
| --- | --- | --- | --- |
| `Small` | `26` | `12` | `4` |
| `Medium` | `32` | `14` | `6` |
| `Large` | `40` | `16` | `8` |
| `Fit` | Use `height`; defaults to `32` when unset | — | — |

### SegmentedItem

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `text` | `const char *` | `nullptr` | Text |
| `tooltip` | `const char *` | `nullptr` | Hover hint |
| `iconCodepoint` | `uint32_t` | `0` | Font icon |
| `selectedIconCodepoint` | `uint32_t` | `0` | Selected icon; icon shape transitions on switch; `0` uses `iconCodepoint` |
| `iconSrc` | `const void *` | `nullptr` | Image icon |
| `iconStyle` | `FontIconStyle` | `{}` | Font icon style |
| `disabled` | `bool` | `false` | Disabled |
| `data` | `int` | `0` | Application data |

### Methods

| Method | Returns | Description |
| --- | --- | --- |
| `items(list, notify)` | `Segmented &` | Replace options; also accepts text list; keep selection if still valid |
| `selectedIndex(i, notify)` | `Segmented &` | Select; out of range or disabled no-op |
| `selectedIndex()` | `int` | Current selection; `HIYUI_NO_SELECTION` if none selectable |
| `itemData(i)` | `int` | Application data; returns `0` if out of range |
| `itemText(i, text)` | `Segmented &` | Update text, does not trigger `onChange()` |
| `disableItem(i, disable = true, notify)` | `Segmented &` | Disable or enable single item |
| `activeColor(ThemeRole)`, `activeBg(ThemeRole)`, `textColor(ThemeRole)` | `Segmented &` | Bind colors to theme roles |
| `onChange(f)` | `Segmented &` | `f(int index)` |

Disabling current selection picks first available left; if none, first available right. All disabled means none selected; re-enabling picks that item.

## Related Pages

- [Events](/en/core/event-system)
- [Internationalization](/en/core/i18n)
- [Theme](/en/styling/theme)
