---
title: Platform Abstraction Layer
---

# Platform Abstraction Layer

PAL unifies display, input, clipboard, file I/O, and DPI across platforms. Header: `<hiyui/platform/pal.h>`.

```cpp
if (pal::caps().hasWindowManager) showWindowButtons();
pal::setClipboardText("Copied");
int px = scaled(16);   // 16 logical pixels to screen pixels
```

## Backends

Use `HIYUI_BACKEND` to choose the platform, and `HIYUI_RENDER_BACKEND` to choose rendering (software, OpenGL ES, etc.).

| Backend | Platforms |
| --- | --- |
| `SDL` | Windows, Linux, macOS, Android |
| `FBDEV` | Linux framebuffer with evdev input; software rendering only, bitmap fonts by default |
| `EMSCRIPTEN` | Browser |
| `CUSTOM` | Custom platform interface |
| `EMBEDDED` | MCU/RTOS, not yet available; configuration fails if selected |

See [Build Options](/en/build/options) for dependencies and configuration.

## Interface

| Function | Return | Description |
| --- | --- | --- |
| `pal::display()` | `DisplayBackend &` | Current display backend |
| `pal::input()` | `InputBackend &` | Current input backend |
| `pal::caps()` | `SystemCaps` | Platform capabilities |
| `pal::run(tick)` | `void` | Main loop; repeatedly calls `tick`, exits when `tick` returns `false` |
| `pal::setClipboardText(text)` | `void` | Write to clipboard (UTF-8); does nothing if unsupported |
| `pal::getClipboardText()` | `std::string` | Read from clipboard; returns empty string if unsupported or empty |
| `pal::readFileBytes(path, out, maxBytes)` | `bool` | Read file; reads only first part if over `maxBytes`; returns `false` on failure |
| `pal::writeFileBytes(path, data, size)` | `bool` | Write and overwrite file; returns `false` on failure |

`Application` already calls `pal::run()`, so apps usually do not call it directly.

## Platform Capabilities

`SystemCaps` fields:

| Field | Type | Default | Description |
| --- | --- | --- | --- |
| `hasFilesystem` | `bool` | `true` | Can access files |
| `hasGpu` | `bool` | `false` | Supports GPU acceleration |
| `hasTouch` | `bool` | `false` | Has touch input |
| `hasWindowManager` | `bool` | `true` | Has desktop window manager |
| `renderBackend` | `RenderBackend` | `Software` | Current rendering method |
| `defaultDpi` | `int` | `96` | Default DPI |
| `screenWidth` | `int` | `800` | Screen width in pixels |
| `screenHeight` | `int` | `600` | Screen height in pixels |
| `dpiScale` | `float` | `1.0f` | Device pixel ratio |

- FBDEV and browser have no window manager; cannot minimize or maximize windows.
- Window transparency, system blur, and other capabilities are queried via `pal::display().surfaceCapabilities`. This is a function pointer; `nullptr` if unsupported. Check before calling.
- For layout: content size, usable area, and input method use [`layoutEnvironment()`](/en/core/responsive#environment-query).

## Scaling

Widgets use logical pixels; display uses physical pixels by multiplying the scale factor.

| Function | Description |
| --- | --- |
| `systemDpiScale()` | System scale: system DPI divided by 96 |
| `uiScale()` | App scale, determined by `Application::resolveContentScale()` |
| `dpiScale()` | Actual scale, equals `systemDpiScale() × uiScale()` |
| `scaled(px)`, `scaledF(px)` | Logical pixels to screen pixels |
| `unscaled(px)` | Screen pixels to logical pixels |
| `scaledLine(px)` | Line width to screen pixels, minimum 1 |
| `queryScreenInfo(index)` | Screen resolution, work area, and scale; `index` defaults to `-1` for primary screen |

`queryScreenInfo()` returns real values on SDL and FBDEV only; other platforms return defaults. Override `resolveContentScale()` to scale UI by screen size. See [Application](/en/core/application).

## Related Pages

- [Build Options](/en/build/options)
- [Responsive Layout](/en/core/responsive)
- [Application](/en/core/application)
