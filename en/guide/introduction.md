---
title: Overview
---

# Overview

Hiy-UI is a C++20 UI library based on LVGL 9. Write UI in C++, run the same code on desktop, Android, browser, and Linux small-screen devices.

```cpp
VBox{.padding = 16, .gap = 8}(
  Label({.text = "Hiy-UI"}),
  Button({.text = "OK"}).onClick([] { save(); })
);
```

## Three Ways to Write

| Style | Purpose | Example |
| --- | --- | --- |
| `{}` | Set initial properties | `Button({.text = "OK"})` |
| `()` | Add child widgets | `VBox{}(title, content)` |
| `.method()` | Bind events, runtime changes | `.onClick(save)` |

See [Widget Syntax](/en/core/syntax-design) for details.

## Supported Platforms

| Backend | Platforms |
| --- | --- |
| `SDL` | Windows, Linux, macOS, Android |
| `FBDEV` | Linux framebuffer device |
| `EMSCRIPTEN` | Browser |
| `CUSTOM` | Custom platform interface |

MCU/RTOS backend `EMBEDDED` not yet available. See [Build Options](/en/build/options) for how to choose.

## Core Objects

| Object | Purpose |
| --- | --- |
| `Application` | Program entry point, manages main loop and windows |
| `Window` | Window that hosts root widget |
| `Widget` | Base class for all widgets |
| `Props` | Initial properties set with `{}`, all fields have defaults |
| `Container` | Widget that can have child widgets |
| `Ref<T>` | Reference to a mounted widget, auto-nulls when widget is destroyed |

Mounted widgets are managed by parent. Destroying the C++ object does not remove the widget from the UI. Use `Ref<T>` to access widgets in callbacks. See [Container and Ref](/en/core/container-ref).

## Ways to Build UI

| Method | Best For | Page |
| --- | --- | --- |
| C++ | All scenarios | [Widgets](/en/widgets/layout) |
| XML | UI/code separation, hot reload | [XML Layout](/en/xml/quick-start) |
| HTML | Web-style content | [HTML Layout](/en/core/html-layout) |
| C / Go / Easy Language | Bindings to other languages | [Language Bindings](/en/languages/) |

## Directory Structure

| Path | Contents |
| --- | --- |
| `include/hiyui` | C++ headers |
| `src` | Library implementation |
| `binding` | C, Go, Easy Language bindings |
| `test/demo/component_gallery` | C++ gallery showing all widgets |

## Next Steps

[Quick Start](/en/guide/quick-start): Build and run your first window.
