---
title: Window Creation and Configuration
---

# Window Creation and Configuration

Call `createWindow()` in `Application::setup()` to create a window. The window is owned by `Application`.

```cpp
auto &window = createWindow({.title = "Editor", .width = 1024, .height = 720});
window.root(EditorView{});
```

## WindowProps

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `title` | `const char *` | `"Hiy-UI"` | Title, UTF-8 |
| `width` | `int` | `800` | Width, pixels |
| `height` | `int` | `600` | Content area height, pixels; for borderless windows, title bar and menu bar height are additional |
| `borderless` | `bool` | `false` | Borderless window; see [Borderless Windows](/en/window/borderless) |
| `resizable` | `bool` | `true` | Allow resizing by dragging |
| `shadow` | `bool` | `true` | Window shadow; borderless windows only |
| `x`, `y` | `int` | `-1` | Initial position, pixels; `-1` centers the window |
| `titleBar` | `TitleBarProps` | `{}` | Title bar; borderless windows only |
| `enterAnimation` | `WindowAnimation` | `{}` | Open animation |
| `exitAnimation` | `WindowAnimation` | `{}` | Close animation |
| `menuBar` | `MenuBarProps` | `{}` | Menu bar style; desktop borderless windows only |
| `initiallyHidden` | `bool` | `false` | Remain hidden after creation until `show()` is called; desktop only |
| `background` | `WindowBackground` | `{}` | Window background; see [Window Background](#window-background) |

FBDEV backend uses device resolution.

### WindowAnimation

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `type` | `WindowAnimationType` | `None` | Animation type |
| `duration` | `uint32_t` | `0` | Duration, milliseconds; `0` uses theme default |
| `easing` | `Ease` | `Ease::InOut` | Easing curve |

| `WindowAnimationType` Value | Description |
| --- | --- |
| `None` | No animation |
| `Fade` | Fade in/out |
| `Scale` | Scale from center |
| `ElasticScale` | Elastic scale from center |
| `Flip3D` | 3D flip |

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `root(Widget &&tree)` | `void` | Mount widget tree in content area and fill it |
| `title(const char *)` | `Window &` | Set title; `nullptr` for empty title |
| `title(const LocalizedText &)` | `Window &` | Set localizable title; automatically updates when language changes |
| `size(w, h)` | `Window &` | Set size; `h` is content area height |
| `position(x, y)` | `Window &` | Set position |
| `resizable(bool)` | `Window &` | Allow or disallow resizing |
| `show()`, `hide()` | `void` | Show, hide |
| `minimize()`, `maximize()`, `restore()` | `void` | Minimize, maximize, restore; desktop only |
| `close()` | `void` | Close; destroyed after animation completes if close animation exists |
| `onCloseRequest(handler, handle)` | `Window &` | Callback before close, parameter is `WindowCloseEvent &`; can bind multiple times |
| `requestBack()` | `bool` | Execute a back operation; see [Back Request](/en/window/multi-window#back-request) |
| `menu(items)` | `Window &` | Set menu bar; see [Application Menu Bar](/en/window/borderless#application-menu-bar) |
| `background(WindowBackground)` | `Window &` | Change window background; `{}` restores theme background |
| `backgroundMode()` | `WindowBackgroundMode` | Actual background mode in use |
| `isShown()`, `isMaximized()`, `isResizable()`, `isBorderless()` | `bool` | Query window state |

## Close Confirmation

Call `cancel()` in the callback to prevent closing; call `close()` again after user confirmation:

```cpp
window.onCloseRequest([](WindowCloseEvent &request) {
  if (hasUnsavedChanges()) {
    request.cancel();
    showSaveDialog();
  }
});
```

If any callback calls `cancel()`, the window is kept.

## Title Localization

```cpp
window.title(tr("app.window.title", "Settings"));
```

Language pack registration: see [Localization](/en/core/i18n).

## Window Background

```cpp
auto &window = createWindow({
  .title = "Editor",
  .background = {.mode = WindowBackgroundMode::SystemBlur},
});
```

| `WindowBackground` Field | Type | Default | Description |
| --- | --- | --- | --- |
| `image` | `BgImage` | `{}` | Background image, `Content` mode only; uses theme background color when empty |
| `blur` | `Backdrop` | `{.opacity = 255}` | Blur of background image; radius in logical pixels; `HIYUI_NONE_INT` uses theme radius, `0` disables blur |
| `overlay` | `Overlay` | `{}` | Color overlay on background; when not set, images and system blur use theme color; transparent mode does not apply overlay |
| `mode` | `WindowBackgroundMode` | `Content` | Background mode |

| `WindowBackgroundMode` Value | Description |
| --- | --- |
| `Content` | Theme background color or background image |
| `Transparent` | Transparent, shows content behind the window; uses theme background color when unsupported |
| `SystemBlur` | System blurs content behind the window; uses theme background color when unsupported |

`Transparent` and `SystemBlur` are available on desktop only and ignore `image` and `blur`.

| System | `SystemBlur` |
| --- | --- |
| Windows 10, 11 | Supported |
| Windows 7 | Supported when Aero is enabled |
| Windows 8, 8.1 | Not supported |
| macOS | Supported |
| Linux X11 | Available when compositor supports blur |
| Linux Wayland | Not supported; transparent is available |

System settings or window state may temporarily prevent blur from showing; `backgroundMode()` only indicates whether the request succeeded.

Background image file paths are copied; when using image descriptors, pixel data must remain valid until the background is replaced or the window is destroyed.

See [Constants and Sentinel Values](/en/core/constants) for sentinel values.

## Low-Level Objects

| Method | Returns | Description |
| --- | --- | --- |
| `display()` | `_lv_display_t *` | LVGL display object |
| `screenActive()` | `lv_obj_t *` | LVGL screen object for this window; `nullptr` if window creation failed |
| `sdlWindow()` | `SDL_Window *` | SDL window; `nullptr` for non-SDL backends |

## Related Pages

- [Borderless Windows](/en/window/borderless)
- [Multi-Window](/en/window/multi-window)
- [Application](/en/core/application)
