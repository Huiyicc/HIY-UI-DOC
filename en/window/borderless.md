---
title: Borderless Window
---

# Borderless Window

Remove the system title bar and border, replace with a custom-drawn title bar by Hiy-UI.

```cpp
auto &window = createWindow({
  .title = "Player",
  .width = 900,
  .height = 560,
  .borderless = true,
});
```

Content placed in `root()` always appears below the title bar; no need to reserve space manually. `width` and `height` are content area dimensions. Actual window height includes the title bar and menu bar on top. Dragging, edge resizing, maximization, and shadow are handled by the library. Query platform support with `hook::supportsBorderless()` (`<hiyui/platform/window_hook.h>`); check window creation success with `Window::isBorderless()`.

## Title Bar

Set via `WindowProps::titleBar`.

| `TitleBarProps` Field | Type | Default | Description |
| --- | --- | --- | --- |
| `title` | `const char *` | `nullptr` | Title; empty uses window title |
| `iconMode` | `TitleBarIcon` | `Self` | Icon source |
| `iconSrc` | `const char *` | `nullptr` | Icon path, used in `Custom` mode |
| `iconBytes` | `const uint8_t *` | `nullptr` | PNG image data, used in `Bytes` mode; must remain valid while title bar exists |
| `iconByteSize` | `size_t` | `0` | Length of `iconBytes` |
| `iconSize` | `int` | `16` | Icon size in logical pixels |
| `height` | `int` | `32` | Title bar height in pixels |
| `bg` | `uint32_t` | `HIYUI_DEFAULT` | Background color, default follows theme |
| `textColor` | `uint32_t` | `HIYUI_DEFAULT` | Text color, default follows theme |
| `fontSize` | `int` | `0` | Font size; `0` uses theme size |
| `items` | `TitleBarItem` | `Default` | Which elements to display |
| `layout` | `TitleBarLayout` | `PlatformDefault` | Button position |
| `buttonStyle` | `TitleBarButtonStyle` | `PlatformDefault` | Button appearance |
| `btnSize` | `int` | `24` | Window button size in pixels |
| `transitionMs` | `int` | `150` | Button hover transition duration in milliseconds |
| `bottomShadow` | `bool` | `false` | Soft shadow at bottom |

| `TitleBarIcon` Value | Description |
| --- | --- |
| `None` | No icon |
| `Self` | Program's own icon; not shown if platform unsupported |
| `Custom` | Use `iconSrc` |
| `Bytes` | Use `iconBytes` |

| `TitleBarItem` Value | Description |
| --- | --- |
| `Title` | Title |
| `Min` | Minimize button |
| `Max` | Maximize button |
| `Close` | Close button |
| `Default` | All |

`TitleBarItem` can combine with `|`, for example `TitleBarItem::Title | TitleBarItem::Close`.

| `TitleBarLayout` Value | Description |
| --- | --- |
| `PlatformDefault` | Platform default |
| `Right` | Title on left, minimize/maximize/close buttons on right |
| `Left` | Close/minimize/maximize buttons on left, icon and title centered |

| `TitleBarButtonStyle` Value | Description |
| --- | --- |
| `PlatformDefault` | macOS red-yellow-green buttons on `Left` layout on Apple platforms, standard buttons otherwise |
| `Standard` | Standard buttons |
| `MacOS` | macOS red-yellow-green buttons |

Use macOS style on any platform:

```cpp
auto &window = createWindow({
  .title = "Preview",
  .borderless = true,
  .titleBar = {.layout = TitleBarLayout::Left, .buttonStyle = TitleBarButtonStyle::MacOS},
});
```

In XML, use `titleBarLayout` and `titleBarButtonStyle` attributes; see [XML Window](/en/xml/quick-start#xml-window).

## Application Menu Bar

Set menu with `Window::menu()`, style with `WindowProps::menuBar`. Desktop borderless windows only.

```cpp
window.menu({
  {.text = "File", .children = {
    {.text = "New", .action = [](MenuContext &) { newFile(); },
     .accelerator = {.sdlKey = 'n', .primary = true}},
    {.separator = true},
    {.text = "Quit", .action = [](MenuContext &) { quitApp(); }},
  }},
});
```

Call `menu()` again to replace entirely, pass empty list to clear.

| `MenuBarItem` Field | Type | Default | Description |
| --- | --- | --- | --- |
| `text` | `const char *` | `nullptr` | Text |
| `iconCodepoint` | `uint32_t` | `0` | Icon codepoint; `0` means no icon |
| `iconStyle` | `FontIconStyle` | `{}` | Icon style |
| `disabled` | `bool` | `false` | Disabled |
| `children` | `std::vector<ContextMenuItem>` | empty | Dropdown items |
| `localizedText` | `std::optional<LocalizedText>` | empty | Translatable text, replaces `text` when set |

| `ContextMenuItem` Field | Type | Default | Description |
| --- | --- | --- | --- |
| `text` | `const char *` | `nullptr` | Text |
| `shortcut` | `const char *` | `nullptr` | Shortcut text on right; auto-generated from `accelerator` if empty |
| `iconCodepoint` | `uint32_t` | `0` | Font icon codepoint; non-zero overrides `iconSrc` |
| `iconSrc` | `const void *` | `nullptr` | Image, file path or `lv_image_dsc_t*` |
| `iconStyle` | `FontIconStyle` | `{}` | Icon style |
| `separator` | `bool` | `false` | Separator line; other fields ignored |
| `disabled` | `bool` | `false` | Disabled |
| `children` | `std::vector<ContextMenuItem>` | empty | Submenu |
| `action` | `std::function<void(MenuContext &)>` | empty | Click callback |
| `accelerator` | `HotkeySpec` | `{}` | Hotkey; `sdlKey` of `0` means no hotkey |
| `localizedText` | `std::optional<LocalizedText>` | empty | Translatable text, replaces `text` when set |

| `MenuBarProps` Field | Type | Default | Description |
| --- | --- | --- | --- |
| `height` | `int` | `36` | Height in logical pixels |
| `bg` | `uint32_t` | `HIYUI_DEFAULT` | Background color |
| `textColor` | `uint32_t` | `HIYUI_DEFAULT` | Text color |
| `hoverColor` | `uint32_t` | `HIYUI_DEFAULT` | Hover color |
| `activeColor` | `uint32_t` | `HIYUI_DEFAULT` | Color when dropdown opens |
| `fontSize` | `int` | `0` | Font size; `0` uses theme size |
| `itemPaddingX` | `int` | `12` | Menu item left/right padding |
| `popupMode` | `PopupMode` | `Inline` | Dropdown popup style |

### Platform Behavior

| Platform | Behavior |
| --- | --- |
| Windows, Linux | Menu bar below title bar; first menu set increases window height, clearing restores it |
| macOS | Menu in system top menu bar, not in window; window height unchanged |

macOS system menu:

- Supports text, separators, disabled state, multi-level submenus, font icons, hotkeys; does not show `shortcut` text or `iconSrc` images.
- In `accelerator`, `primary` or `meta` maps to Command, `ctrl` maps to Control. `{.sdlKey = 'n', .primary = true}` displays as ⌘N.
- Custom menu inserted after system app menu and before Window menu. Removed when window destroyed; system menus remain.
- App name and Dock icon read from Info.plist `CFBundleName`, `CFBundleIconFile`. Outside `.app` bundle uses process name and system default icon.

## Related Pages

- [Window Creation and Configuration](/en/window/window-api)
- [Constants and Sentinel Values](/en/core/constants)
