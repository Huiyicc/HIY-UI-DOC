---
title: Application
---

# Application

Application entry point. Create a subclass, build windows and UI in `setup()`, then call `run()` in `main()`.

```cpp
class App final : public Application {
  void setup() override {
    auto &window = createWindow({.title = "Settings", .width = 800, .height = 600});
    window.root(VBox({.padding = 16})(Label({.text = "Ready"})));
  }
};

int main() { return App{}.run(); }
```

## Header

`#include <hiyui/hiyui.h>`

## Methods

| Method | Returns | Description |
| --- | --- | --- |
| `run()` | `int` | Calls `setup()`, enters the main loop; returns after `quit()` is called or all windows close. Returns `0` on normal exit, `1` if FBDEV startup fails or event handling throws |
| `quit()` | `void` | Request to exit the main loop |
| `current()` | `Application *` | Current application instance |
| `setup()` | `void` | Override in subclass; called once before the main loop starts |
| `createWindow(title, size)` | `Window &` | Create a window; owned and destroyed by `Application` |
| `createWindow(WindowProps)` | `Window &` | Same as above, with complete window properties |
| `navigate(target, transition)` | `void` | Switch to target window and record history; default `Transition::SlideLeft` |
| `goBack(transition)` | `void` | Return to previous window; default `Transition::SlideRight` |
| `resolveContentScale(const ScreenInfo &)` | `float` | Override as needed to return content scale factor; default `1.0` |

One process creates one `Application`. See `WindowProps` fields in [Window Creation and Configuration](/en/window/window-api).

## Transition

| Value | Description |
| --- | --- |
| `None` | Direct switch |
| `SlideLeft` | Slide in from right to left |
| `SlideRight` | Slide in from left to right |
| `SlideUp` | Slide in from bottom to top |
| `SlideDown` | Slide in from top to bottom |
| `Fade` | Fade in/out |

## Screen Scaling

Override `resolveContentScale()` to scale the UI based on screen size. Return value is constrained to `1.0`–`2.0`, called before loading fonts and when DPI changes or the window moves to another screen.

```cpp
float resolveContentScale(const ScreenInfo &screen) override {
  return screen.workW >= 2560 ? 1.25f : 1.0f;
}
```

| `ScreenInfo` Field | Type | Default | Description |
| --- | --- | --- | --- |
| `displayIndex` | `int` | `0` | Display index |
| `physW`、`physH` | `int` | `0` | Screen resolution in physical pixels |
| `workW`、`workH` | `int` | `0` | Work area size (excluding taskbar) in physical pixels |
| `dpr` | `float` | `1.0f` | System DPI scale factor |

## Related Pages

- [Quick Start](/en/guide/quick-start)
- [Window Creation and Configuration](/en/window/window-api)
- [Multi-Window](/en/window/multi-window)
