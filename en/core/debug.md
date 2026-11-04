---
title: Debug Tools
---

# Debug Tools

Display widget outlines, frame rate, and memory usage to debug layout and performance.

```sh
cmake -B build -DHIYUI_DEBUG_OUTLINE=ON -DHIYUI_DEBUG_PERF=ON -DHIYUI_DEBUG_MEM=ON
DEBUG=1 ./app
```

## Build Options

Three features have independent switches; off by default. Disabled features don't link into the program; functions have no effect.

| CMake Option | Android `local.properties` | Default | Feature |
| --- | --- | --- | --- |
| `HIYUI_DEBUG_OUTLINE` | `hiyui.debugOutline=true` | `OFF` | Widget outlines |
| `HIYUI_DEBUG_PERF` | `hiyui.debugPerf=true` | `OFF` | FPS, render time, CPU usage |
| `HIYUI_DEBUG_MEM` | `hiyui.debugMem=true` | `OFF` | Memory and peak |

Browser builds don't support performance and memory monitors.

## Widget Outlines

Draw 1px red outline around all widgets (including overlays):

```cpp
#include <hiyui/misc/debug.h>

hiyui::setComponentOutline(true);
```

| Function | Returns | Description |
| --- | --- | --- |
| `setComponentOutline(enabled)` | `void` | Enable or disable outlines; takes effect at runtime |
| `componentOutline()` | `bool` | Current state; `false` if not compiled in |

Environment variable `DEBUG=1` at startup auto-enables outlines. XML module has `setXmlDebugOutline()` and `xmlDebugOutline()` with same behavior.

## Performance and Memory Monitors

Enabled features auto-display at startup; no function calls or environment variable needed.

| Monitor | Position | Content |
| --- | --- | --- |
| Performance | Bottom-right | FPS, render time, CPU usage |
| Memory | Bottom-left | Process memory and peak; updates every 300ms. Shows `RSS n/a` if unavailable |

CPU usage is system-wide on Windows and Linux. On Android it's process-only; single full core is 100%, capped at 100% when higher.

## Related Pages

- [Application](/en/core/application)
- [Build Options](/en/build/options)
