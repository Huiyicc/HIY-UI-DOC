---
title: Advanced Widgets
---

# Advanced Widgets

Widgets with overlay layers, internal structure, or large data. Full fields for each widget see [API Reference](/en/api-reference/).

## Widget Overview

| Category | Widgets |
| --- | --- |
| Container | `Card`, `Carousel`, `TitleBar` |
| Navigation | [Tabs](/en/widgets/navigation#tabs), [TabsEx](/en/widgets/navigation#tabsex), [Menu](/en/widgets/navigation#menu), [MenuBar](/en/widgets/navigation#menubar), [Segmented](/en/widgets/navigation#segmented), [Pagination](/en/widgets/navigation#pagination) |
| Picker | `Dropdown`, `DatePicker`, `TimePicker`, `ColorPicker` |
| Overlay | `ContextMenu`, `PopupPanel` |
| Data | `List`, `TemplateList<T>`, `Table`, `Tree`, `ChatList` |
| Dialog | `ConfirmDialog`, `MessageBox`, `Toast` |
| Chart | `LineChart`, `BarChart`, `PieChart`, `GaugeChart`, `WaveformChart`, `ComboChart` |

## Dropdown

```cpp
Dropdown dropdown({.selectedIndex = 1});
dropdown.init(parent);
dropdown.items({{"Small"}, {"Medium"}, {"Large"}});
dropdown.onChange([&] { setSize(dropdown.selectedIndex()); });
```

## Date, Time, and Color Pickers

`presentation` controls panel display mode:

```cpp
DatePicker picker({
  .placement = DatePickerPlacement::BottomRight,
  .presentation = PickerPresentation::Auto,
});
picker.init(parent);
```

| `PickerPresentation` Values | Description |
| --- | --- |
| `Auto` | Available width < 720 uses bottom panel, else pop-out |
| `Anchored` | Pop out next to input; direction from `placement` |
| `BottomSheet` | Full-width panel at window bottom; ignores `placement` |

Available width from [`WindowArea.availableArea`](/en/core/responsive#window-area); excludes safe area and keyboard occlusion.

| Situation | Behavior |
| --- | --- |
| Window resizes while open | Re-layout current mode; content scrolls if needed |
| Available area empty, or input destroyed, hidden, moved to other window | Close panel |
| Back request | Close panel; do not pass to page behind |
| Theme switch | Close date/time panel; color panel closes if `palette()` not set, updates if set |
| DPI change | Close date/time panel; color panel re-layout |

When `ColorPickerProps::panelMode` is `true`, color panel embeds in parent container; `presentation` ignored.

### ColorPicker Palette

`palette()` affects only current picker; does not change global theme:

```cpp
ColorPicker picker({.color = 0x2196F3});
picker.init(parent).palette({
  .bg = 0x252526, .inputBg = 0x1e1e1e, .textColor = 0xcccccc,
  .secondaryTextColor = 0x9d9d9d, .borderColor = 0x3f3f46, .accentColor = 0x0078d4,
});
```

| `ColorPickerPalette` Field | Type | Default | Description |
| --- | --- | --- | --- |
| `bg` | `uint32_t` | `HIYUI_DEFAULT` | Panel background |
| `inputBg` | `uint32_t` | `HIYUI_DEFAULT` | Input and unselected mode button background |
| `textColor` | `uint32_t` | `HIYUI_DEFAULT` | Input text |
| `secondaryTextColor` | `uint32_t` | `HIYUI_DEFAULT` | Labels and unselected mode text |
| `borderColor` | `uint32_t` | `HIYUI_DEFAULT` | Panel, swatch, input borders |
| `accentColor` | `uint32_t` | `HIYUI_DEFAULT` | Focus border and selected mode button |

`HIYUI_DEFAULT` means follow theme; see [Constants and Sentinel Values](/en/core/constants).

- Callable before mount; no-op after destruction.
- Does not change selected color, edited value, input mode, panel open/close state; already-open panel updates immediately.
- `palette({})` restores all to follow theme.

## Overlays

`Dropdown`, pickers, `ContextMenu`, `PopupPanel` display in separate overlay layers. Parent widget, scroll container, or window closure closes overlay.

### PopupPanel

| `PopupMode` Values | Description |
| --- | --- |
| `Inline` | Default; pop in window |
| `Window` | Pop in system child window (desktop SDL only); falls back to `Inline` if no window manager or `closeOnOutsideClick` is `false` |

Panel closure destroys child widgets created in constructor.

### ContextMenu

```cpp
ContextMenu::open(items, x, y, screen, owner, mode, maxHeight, closed);
ContextMenu::close(screen);
```

| Parameter | Description |
| --- | --- |
| `items` | Menu items; copied at call |
| `x`, `y` | Physical pixel coordinates on screen |
| `screen` | Screen containing menu |
| `owner` | Owner widget; may be null |
| `closed` | Callback once menu closes; can open menu again here; not called if open fails |

`open()` returns success. `close()` repeated no-op.

Menu item `localizedText` can be set to return value of `tr()` or `trn()`; overrides `text`. Built-in menu items like copy/paste auto-translate.

## Data Widgets

| Widget | Data |
| --- | --- |
| `List` | `ListItem` array |
| `TemplateList<T>` | Data array and `ItemTemplate<T>` |
| `Table` | `TableColumn`, `TableRow` |
| `Tree` | `TreeNodeConfig` |
| `ChatList` | `ChatItem` |

`TemplateList`, `Table`, `Tree` create widgets only for visible rows; smooth scroll with large data. After data change, call widget refresh or batch update method.

## Dialogs and Notifications

```cpp
Toast::success(tr("app.saved", "Saved"));
```

`Toast::info()`, `success()`, `warning()`, `error()` show 3000 ms default; `duration` of `0` disables auto-close. Default position is `ToastPosition::TopCenter`.

`ConfirmDialogProps::confirmText`, `cancelText` and `MessageBoxProps::confirmText` default to `nullptr`, use built-in button text, auto-update on language change.

Do not save pointers to dialog internals in callbacks.

## Localized Text

Below methods accept `LocalizedText`; auto-update on language change. Each has `const char *` overload; after call text is fixed and no longer translated.

| Method | Returns | Description |
| --- | --- | --- |
| `Card::title(text)` | `Card &` | Card title; auto-create title area if none |
| `TitleBar::title(text)` | `TitleBar &` | Title bar text |
| `Tabs::itemText(index, text)` | `Tabs &` | Tab at `index`, from 0 |
| `Menu::itemText(index, text)` | `Menu &` | Pre-order count including parents and separators |
| `Segmented::itemText(index, text)` | `Segmented &` | Segment at `index`, from 0 |
| `Dropdown::itemText(index, text)` | `Dropdown &` | Item at `index`, from 0 |
| `Dropdown::placeholder(text)` | `Dropdown &` | Placeholder text; `nullptr` restores default |
| `DatePicker::placeholder(text)` | `DatePicker &` | Placeholder text; `nullptr` restores default |
| `TimePicker::placeholder(text)` | `TimePicker &` | Placeholder text; `nullptr` restores default |
| `ConfirmDialog::title()`, `content()`, `confirmText()`, `cancelText()` | `ConfirmDialog &` | Title, body, buttons |
| `MessageBox::title()`, `content()`, `confirmText()` | `MessageBox &` | Title, body, button |
| `Toast::message(text)` | `Toast &` | Message text |

```cpp
tabs.itemText(0, tr("settings.general", "General"))
    .itemText(1, tr("settings.advanced", "Advanced"));
```

- Index out of bounds is no-op.
- Language change preserves selected item, content panel, selected value.
- Replacing all items with `items()` clears translation bindings on items.
- `Menu` separator only updates existing group titles.
- Dialog after shown can only update already-created text areas. Need to bind title/body after show: pass non-empty string at creation (can be `""`).
- Picker date titles, weekday names, confirm button, and dropdown search hint and no-results hint auto-translate.

Language packs see [Internationalization](/en/core/i18n).

## Pagination Width

`PaginationProps::width` defaults to `HIYUI_AUTO`, showing all pages. After setting width or calling `fillWidth()`, page count varies with container width; current page unchanged.

```cpp
Pagination pagination({.total = 500, .pageSize = 10, .buttonSize = 32});
pagination.init(parent).fillWidth();
pagination.onChange([](int page) { loadPage(page); });
```

## Charts

LineChart, BarChart, PieChart, GaugeChart and WaveformChart use shared chart configuration. ComboChart has separate category, series and interaction configuration.

## ComboChart

Lines, curves and grouped bars share a category axis and viewport, with optional secondary Y axis.

### Header

`#include <hiyui/widget/chart/combo_chart.h>`

### Minimal Example

Overlay bars and a curve inside a mounted `parent`.

```cpp
ComboChart chart({.pointCount = 3, .dualYAxis = true});
chart.init(parent).fillWidth();
int sales = chart.addSeries({.type = ComboSeriesType::Bar, .name = "Sales"});
int rate = chart.addSeries({.type = ComboSeriesType::Curve, .name = "Growth",
                            .yAxis = ComboYAxis::Secondary});
chart.data(sales, {120, 180, 150}).data(rate, {10, 20, 15});
chart.xLabels({"Jan", "Feb", "Mar"});
chart.y2Range(0, 100).axisUnit(ComboYAxis::Secondary, "%");
```

### Props

Dimensions and spacing use theme logical pixels. Invalid creation configuration leaves the widget unmounted.

| Field | Type | Default | Description |
|---|---|---|---|
| `title` | `const char*` | `nullptr` | Copied title; empty text takes no title space |
| `width` | `int` | `HIYUI_AUTO` | Automatic width or a positive value |
| `height` | `int` | `300` | Positive height |
| `padding` | `int` | `16` | Nonnegative padding |
| `bg` | `uint32_t` | `HIYUI_DEFAULT` | Background color |
| `legend` | `LegendPosition` | `Top` | Legend placement |
| `legendToggle` | `bool` | `true` | Click legend to toggle series visibility |
| `pointCount` | `int` | `12` | Positive, fixed category capacity |
| `dualYAxis` | `bool` | `false` | Enable the right Y axis |
| `yAxis` | `ComboAxisConfig` | `{}` | Left axis configuration |
| `y2Axis` | `ComboAxisConfig` | `{}` | Right axis configuration |
| `yTickCount` | `int` | `5` | Shared major tick count, including endpoints; at least 2 |
| `showHorizontalGrid` | `bool` | `true` | Horizontal grid |
| `showVerticalGrid` | `bool` | `false` | Vertical grid |
| `barGap` | `int` | `4` | Nonnegative gap, reduced when space is limited |
| `barMaxWidth` | `int` | `32` | Positive maximum bar width |
| `interaction` | `ComboInteractionConfig` | `{}` | Interaction switches |

`ComboAxisConfig`:

| Field | Type | Default | Description |
|---|---|---|---|
| `min` | `int32_t` | `0` | Manual range lower bound |
| `max` | `int32_t` | `100` | Manual range upper bound; requires `min < max` |
| `autoRange` | `bool` | `true` | Use full data of visible series on this axis; ignore `min/max` |
| `label` | `const char*` | `nullptr` | Axis title, copied at call time |
| `unit` | `const char*` | `nullptr` | Unit, copied at call time |

`ComboInteractionConfig`:

| Field | Type | Default | Description |
|---|---|---|---|
| `crosshair` | `bool` | `true` | Category indicator |
| `tooltip` | `bool` | `true` | Category readings |
| `zoom` | `bool` | `true` | Desktop wheel zoom |
| `pan` | `bool` | `true` | Drag to pan |

`ComboSeriesConfig`:

| Field | Type | Default | Description |
|---|---|---|---|
| `type` | `ComboSeriesType` | `Line` | Drawing type |
| `name` | `const char*` | `nullptr` | Copied series name |
| `color` | `uint32_t` | `HIYUI_DEFAULT` | Palette color; `0` means black |
| `yAxis` | `ComboYAxis` | `Primary` | `Secondary` requires `dualYAxis` |
| `visible` | `bool` | `true` | Include in drawing, range and tooltip |
| `lineWidth` | `int` | `2` | Positive logical pixels |
| `showPoints` | `bool` | `true` | Show data points |
| `pointRadius` | `int` | `2` | Nonnegative logical pixels |
| `areaFill` | `bool` | `false` | Fill beneath the line |
| `areaOpacity` | `uint8_t` | `60` | Fill opacity, 0–255 |

Line, point and area styles only affect `Line/Curve`. `ComboSeriesType`:

| Value | Description |
|---|---|
| `Line` | Straight segments between points |
| `Bar` | Grouped bars within each category |
| `Curve` | Curve between points |

`ComboYAxis`:

| Value | Description |
|---|---|
| `Primary` | Left axis |
| `Secondary` | Right axis |

### Runtime Methods

Chainable methods support lvalues and rvalues. Title, category labels, axis text and axis configuration may be set before mounting. Data, series and viewport operations require a mounted widget.

| Method | Returns | Description |
|---|---|---|
| `init(parent)` | `ComboChart& / &&` | Mount under a parent widget |
| `addSeries(config)` | `int` | Stable series index; `HIYUI_CHART_SERIES_NONE` on failure |
| `data(index, values)`, `data(index, values, count)` | `ComboChart& / &&` | Copy and replace data; empty input clears; oversized input is ignored |
| `pushValue(index, value)` | `ComboChart& / &&` | Drop oldest value when full; other series, labels and viewport do not move |
| `clearSeries(index)` | `ComboChart& / &&` | Clear data, retain series identity and style |
| `seriesVisible(index, visible)` | `ComboChart& / &&` | Update drawing, legend, range and tooltip |
| `seriesName(index, text)` | `ComboChart& / &&` | Name or `LocalizedText` binding |
| `title(text)` | `ComboChart& / &&` | Title or translation binding |
| `xLabels(labels)` | `ComboChart& / &&` | Strings or translations; remaining categories use 1-based numbers; empty resets; oversized input is ignored |
| `yAxis(config)`, `y2Axis(config)` | `ComboChart& / &&` | Replace complete axis configuration and text bindings; right axis requires `dualYAxis` |
| `axisLabel(axis, text)`, `axisUnit(axis, text)` | `ComboChart& / &&` | Axis title, unit or translation binding |
| `yRange(min, max)`, `y2Range(min, max)` | `ComboChart& / &&` | Set manual range while retaining text bindings; requires `min < max` |
| `viewport(first, count)` | `ComboChart& / &&` | Zero-based first category and positive count, bounded by capacity |
| `viewAll()` | `ComboChart& / &&` | Restore the full viewport |
| `onSelect(callback, handle)` | `ComboChart& / &&` | Add a user-selection callback; detach independently with `EventHandle` |

### Selection and Missing Values

`ComboChartSelection` contains `dataIndex` and `locked`. Indices start at 0; `HIYUI_CHART_CATEGORY_NONE` means no selection. The callback argument is valid only during the call. Click to lock or unlock, use left/right keys to select, Esc to unlock and double-click to restore the viewport.

`HIYUI_CHART_POINT_NONE` occupies a category without drawing or contributing to range calculations or tooltip readings. Manual ranges use the exact supplied bounds. Automatic ranges do not change with viewport zoom. See [Constants](/en/core/constants).

The parent owns the mounted widget. Destroying its C++ wrapper does not remove it. Invalid series indices and expired widgets do not change state.

## Related Pages

- [Navigation Widgets](/en/widgets/navigation)
- [Internationalization](/en/core/i18n)
- [Responsive Layout](/en/core/responsive)
