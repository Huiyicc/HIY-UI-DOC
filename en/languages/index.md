---
title: Language Bindings
---

# Language Bindings

Beyond C++, Hiy-UI can be used in other languages through the `hiyui-c` runtime library.

| Language | Method | Platforms | Page |
| --- | --- | --- | --- |
| C | Link `hiyui-c` | Same as C++ | [C Binding](/en/languages/c) |
| Go | Dynamically load `hiyui-c.dll`, no cgo needed | Windows amd64 | [Go Binding](/en/languages/go) |
| Easy Language (E) | Module calls `hiyui-c.dll` | Windows x86 | [Easy Language Binding](/en/languages/e) |
| Others | FFI calls exported functions by name | Same as C | [C API Reference](/en/bindings/c/) |

All bindings share the same C interface. Component behavior, styling, events, and lifecycle are identical to C++. Default values, limits, and lifecycle rules in the C++ documentation apply to all bindings.

## Check Runtime Capabilities

The runtime library includes features determined by build options. Query before using optional features:

```c
uint64_t caps = hiyui_c_capabilities();
if (caps & HIYUI_C_CAP_HTML_LAYOUT) {
  /* HTML layout is available */
}
```

Go equivalent: `ui.Capabilities() & ui.CapHtmlLayout`. Complete capability bit list in [C Binding · Version and Capabilities Query](/en/languages/c#version-and-capabilities-query).

C header files and runtime library must be from the same build.

## Mix with Native LVGL

All bindings can directly call `lv_` functions in the runtime to integrate existing LVGL components into the UI; see [Native LVGL Interop](/en/languages/native-lvgl).
