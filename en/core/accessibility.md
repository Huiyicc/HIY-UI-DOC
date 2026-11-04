---
title: Accessibility
---

# Accessibility

Let screen readers read component name, type and state. Most components provide this automatically, only text-free components like icon buttons need supplementary name.

```cpp
Button({.iconCodepoint = HIYUI_ICON_SETTINGS})
    .init(bar)
    .accessibilityName(tr("app.settings", "Settings"))
    .onClick(openSettings);
```

Header file `<hiyui/accessibility/accessibility.h>`, `<hiyui/hiyui.h>` already includes it.

## Platform Support

Build option `HIYUI_ENABLE_ACCESSIBILITY` controls whether to include system accessibility support.

| Platform | Default | System Service |
| --- | --- | --- |
| Windows + SDL | `ON` | UI Automation, works with Narrator、NVDA |
| macOS + SDL | `ON` | NSAccessibility, works with VoiceOver |
| Linux + SDL | `ON` | AT-SPI2, works with Orca |
| Others | `OFF` | Not supported; CMake error when set to `ON` |

`accessibilitySupported()` returns whether current build includes accessibility support. Returns `true` doesn't mean screen reader is active. Unsupported platforms, methods below do nothing.

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `accessibilityName(text)` | `Widget &` | Set name; with `tr()` result updates on language switch |
| `accessibilityDescription(text)` | `Widget &` | Set description; with `tr()` result updates on language switch |
| `labelledBy(ref)` | `Widget &` | Use another component's text as name |
| `accessibility(props)` | `Widget &` | Set multiple items once, see table below |
| `accessibilityRole(role, group = 0)` | `Widget &` | Change component type; keep set name |
| `accessibilityChanged()` | `Widget &` | Notify screen reader to re-read after content change |

- Methods do nothing when component uninitialized.
- Text copied at set time. Auto-unbind when component destroyed.

Use label text as input name:

```cpp
Label label;
label.init(box).text(tr("app.username", "Username"));
Input input;
input.init(box).labelledBy(label.ref());
```

## AccessibilityProps

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `name` | `const char *` | `nullptr` | Name; `nullptr` uses associated label or component text |
| `description` | `const char *` | `nullptr` | Description; `nullptr` clears |
| `automationId` | `const char *` | `nullptr` | Test identifier, doesn't change with language |
| `decorative` | `bool` | `false` | Set `true` screen reader skips, child components still read |

## Component Type

Component sets type automatically on init, usually no need to change.

| `AccessibilityRole` Value | Auto-used Component |
| --- | --- |
| `Window` | Window |
| `Group` | Box、Card、WindowFrame、submenus etc. containers |
| `Text` | Label、Terminal、RichInput |
| `Button` | Button、ToolBar button、TitleBar window button |
| `Checkbox` | Checkbox |
| `Radio` | Radio、Segmented option |
| `Switch` | Switch |
| `Slider` | Slider |
| `Progress` | Progress |
| `Edit` | Input、FloatLabelInput |
| `ComboBox` | Dropdown and options |
| `Tab` | Tabs、TabsEx tab page |
| `MenuItem` | Menu、MenuBar、ContextMenu item |
| `TreeItem` | Tree node |
| `ListItem` | List row |
| `Image` | Image、Icon、Avatar、chart、Spin |
| `Dialog` | MessageBox、ConfirmDialog、PopupPanel |
| `Table` | Table |
| `Cell` | Table data row |

## Screen Reader Operations

| Component | Operation |
| --- | --- |
| Dropdown、Menu parent、Tree node | Expand、collapse |
| Tabs、List、Table row、Tree node | Select, announce new state |
| Table | Read row/column count and column titles; browse by row, announce full-row text |

On Linux, screen reader role names follow `setLocale()` language.

## Related Pages

- [Widget · Tooltips and Accessibility Text](/en/core/widget#tooltips-and-accessibility)
- [Internationalization](/en/core/i18n)
