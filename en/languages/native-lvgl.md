---
title: Native LVGL Interop
---

# Native LVGL Interop

Existing LVGL components can be placed directly into Hiy-UI UI without rewriting. The `hiyui-c` runtime exports all `lv_` functions; component code recompiles with SDK headers.

## Integrate C Component

Link `hiyui::lvgl_native`, which brings LVGL headers and `hiyui::c`:

```cmake
find_package(hiyui-c CONFIG REQUIRED)
add_library(my_component SHARED my_component.c)
target_link_libraries(my_component PRIVATE hiyui::lvgl_native)
```

Component written in standard LVGL style:

```c
#include <lvgl.h>

lv_obj_t *my_widget_create(lv_obj_t *parent) {
  lv_obj_t *obj = lv_obj_class_create_obj(&my_widget_class, parent);
  lv_obj_class_init_obj(obj);
  return obj;
}
```

Mount in Hiy-UI container, then convert to widget handle:

```c
lv_obj_t *obj = my_widget_create(hiyui_wdg_raw(container));
hiyui_widget_t *widget = hiyui_native_wrap(obj);
```

`hiyui_widget_t*` and `lv_obj_t*` are the same pointer; interchangeable.

| Function | Purpose |
| --- | --- |
| `hiyui_wdg_raw(widget)` | Convert widget handle to `lv_obj_t*` |
| `hiyui_native_wrap(obj)` | Convert `lv_obj_t*` to widget handle; `NULL` returns `NULL` |
| `hiyui_native_event_code(code)` | Convert LVGL event code to Hiy-UI event code |

Complete example in `test/package_consumer_native/`: standalone component DLL, events, delete callbacks.

## Integrate C++ Component

C++ SDK links `hiyui::lvgl`. Wrap existing object with `Widget(lv_obj_t*)`, recover pointer with `raw()`.

## Rules

| Rule | Reason |
| --- | --- |
| Link LVGL once | Do not link official LVGL, second `hiyui-c`, or Hiy-UI static libs with LVGL; causes two disconnected object trees |
| Compile with SDK LVGL headers | SDK LVGL structs differ from official; compiling with official headers reads wrong fields |
| Do not init LVGL | `lv_init`, display, input, tick, main loop all managed by Hiy-UI |
| Call on UI thread | `lv_` and `hiyui_` functions UI thread only |
| Clean before DLL unload | Destroy DLL-created objects, unbind callbacks, release font and image references |

Match runtime and SDK by comparing `hiyui_c_interface_fingerprint()` with SDK `manifest.json` `interface.fingerprint`. Mismatch prevents mixing.

## Other Languages

| Language | Entry | Notes |
| --- | --- | --- |
| Go | `hiyui-go/hiyui/lv` | Call `lv.Load()` before use; shared runtime with `hiyui` package; pointer params `unsafe.Pointer`, callback data `0`, data symbols are address variables |
| Easy Language (E) | `@DLL.ecode` `lv_` commands | Pointer params as integer; data symbols and pass-by-value struct functions not generated; see `binding/e/dll/ec/未生成命令.md` |
| Others | `hiyui-c` export table | All `lv_` functions and data exported by name; usable with any FFI binding |

Go with embedded runtime (extracted to temp dir) and component DLL linked by name to `hiyui-c.dll` each load one runtime copy. In this case, place runtime in program directory with fixed filename.

## Limitations

- Data symbol import (`_lv_` functions, fonts) verified on Windows x64 only; x86 unverified.
- Private functions (`_lv_` prefix) and NanoVG internals not exported.

## Related Pages

- [SDK Packaging and Integration](/en/guide/sdk)
- [C Binding](/en/languages/c)
- [C API Reference](/en/bindings/c/)
