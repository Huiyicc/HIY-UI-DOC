---
title: System Tray
---

# System Tray

Display application icon in the desktop notification area or menu bar, respond to clicks and show a menu.

```cpp
#include <hiyui/platform/system_tray.h>

auto tray = SystemTray::create(window, {.tooltip = "App"});
tray->setMenu({
  {.text = "Show", .iconCodepoint = HIYUI_ICON_VISIBILITY, .action = [](MenuContext &) {}},
  {.separator = true},
  {.text = "Quit", .action = [](MenuContext &) {}},
});
```

The tray is owned by the returned `std::unique_ptr` and must be kept alive until no longer needed.

## Props

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `tooltip` | `const char *` | `nullptr` | Hover tooltip |
| `icon` | `TrayIcon` | `TrayIcon::Self` | Icon source |
| `iconSrc` | `const lv_image_dsc_t *` | `nullptr` | ARGB8888 image, used when `icon` is `Custom` |
| `iconSize` | `int` | `0` | Icon edge length in physical pixels; `0` uses system small icon size |

`tooltip` and `iconSrc` are read only during creation.

| `TrayIcon` Value | Description |
| --- | --- |
| `None` | No icon displayed |
| `Self` | Application's own icon |
| `Custom` | Image specified by `iconSrc` |

## Methods

| Method | Return | Description |
| --- | --- | --- |
| `create(window, props)` | `std::unique_ptr<SystemTray>` | Create tray; also accepts `lv_display_t*`, has overload taking `ImageBuffer` icon |
| `valid()` | `bool` | Platform supported and creation succeeded |
| `onLeftClick(f)` | `SystemTray &` | Left click |
| `onRightClick(f)` | `SystemTray &` | Right click; not triggered if menu is set |
| `onDoubleClick(f)` | `SystemTray &` | Left double click |
| `onMiddleClick(f)` | `SystemTray &` | Middle click |
| `onMessageClick(f)` | `SystemTray &` | Bubble notification click, callback takes no parameters |
| `setMenu(items)` | `SystemTray &` | Set right-click menu, `items` is `std::vector<ContextMenuItem>` |
| `setMenuMaxHeight(h)` | `SystemTray &` | Menu maximum height; `0` is 70% of screen work area height |
| `setIcon(icon, src)` | `void` | Change icon; `None` removes it; has overload taking `ImageBuffer` |
| `setTooltip(text)` | `void` | Change tooltip |
| `showMessage(title, text, icon, timeoutMs)` | `void` | Show system bubble notification; `icon` defaults to `TrayMessageIcon::Info`, `timeoutMs` of `0` shows for 10 seconds |

Click callback signature is `void(int32_t screenX, int32_t screenY)`, coordinates in screen space. `ContextMenuItem` is defined in `<hiyui/widget/context_menu.h>`.

| `create()` Result | Situation |
| --- | --- |
| `nullptr` | Host invalid or cannot obtain host window |
| `valid()` is `false` | Platform has no system tray; all method calls have no effect |

`ImageBuffer` icon must be valid ARGB8888 buffer, otherwise creates with no icon; pixels are copied during creation.

## Menu

Menu opens on right click. Popup menu does not show or hide the main window; menu can open when window is hidden. Show and hide the window in callbacks or menu items.

| Platform | Menu Style | Supported | Not Supported |
| --- | --- | --- | --- |
| macOS | System menu | Text, separators, disabled state, submenus, `iconCodepoint`, `accelerator` (`primary` displays as Command) | `iconSrc`, `shortcut` |
| Linux | Desktop-drawn | Text, separators, disabled state, submenus, `iconCodepoint` (16px gray), `action` | `iconSrc`, `shortcut`; `accelerator` display depends on desktop environment |
| Other | Hiy-UI drawn | All fields, follows theme and DPI | |

When Linux desktop environment does not display menu, falls back to Hiy-UI drawn menu. On Linux, `MenuContext` in menu item callback has no associated widget.

Menu uses the tray's display font and scaling, does not appear in taskbar. Menu stops popping up after the tray's window is destroyed.

## Platform Requirements

| Platform | Requirement |
| --- | --- |
| Linux | StatusNotifierWatcher on session bus. GNOME requires AppIndicator extension, otherwise `valid()` is `false` |
| Platforms without system tray | `valid()` is `false` |

Tray icon is a system resource and does not follow theme changes.

## Related Pages

- [Multi-Window](/en/window/multi-window)
- [Borderless Window](/en/window/borderless)
