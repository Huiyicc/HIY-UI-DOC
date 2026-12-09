---
title: Easy Language Binding
---

# Easy Language Binding

Call `hiyui-c.dll` from Easy Language (E). Two modules available:

| Module | Location | Style |
| --- | --- | --- |
| `hiyui-ecom.ec` | `binding/e/ecom/ec` | Object-oriented; components are classes; text auto-converted. Recommended. |
| `hiyui-c.ec` | `binding/e/dll/ec` | Direct C function mapping; script-generated. |

`hiyui-ecom.ec` based on `hiyui-c.ec`; prepare both when using the former.

## Setup

| Required | Description |
| --- | --- |
| x86 `hiyui-c.dll` | Build with `HIYUI_BUILD_C_BINDING=ON` in 32-bit; place in exe directory |
| TextECode | Restore text project to `.ec`, `.e` files |
| Support Libraries | System core, extended functions, special functions |

Restore modules:

```text
cd binding/e/dll/ec
TextECode.exe restore hiyui-c.ec.eproject hiyui-c.ec

cd binding/e/ecom/ec
TextECode.exe restore hiyui-ecom.ec.eproject hiyui-ecom.ec
```

Restore warnings about "Precompiled code ... failed" indicate source issues; do not ignore. IDE "module not found" errors: copy `.ec` to project directory and change `Path` in `.eproject` to filename.

## Object-Oriented Module

| Item | Rule |
| --- | --- |
| Component classes | `<Component>_HIY`, e.g., `按钮_HIY` |
| Creation | `创建` (all defaults), `创建文本`, `创建图标`, `创建布局` etc.; no struct filling needed |
| Text | Pass Easy Language text directly; class handles GBK↔UTF-8 conversion internally |
| Events | Bind with `绑定点击` etc.; write callback as `到数值(&subroutine)`; access event with `事件_取触发组件` etc. inside callback |
| Component lifecycle | Destroyed with parent; call `销毁()` for explicit deletion |
| Resource-owning objects | Window, Ref, State, StyleOverride, ImageBuffer, XML, HTML etc.; auto-released when variable destroyed; can call `销毁` |
| Tri-state bool | Use `辅助.三态值`; `#HIYUI_BOOL_FALSE` is `-1`, not `0` |
| Domain functions | Prefixed with domain, e.g., `应用_运行`, `主题_`, `多语言_` |

Uncovered features callable directly via `hiyui-c.ec` commands.

## Direct Binding Module

| Item | Rule |
| --- | --- |
| Text | DLL uses UTF-8. Call `编码_gb2312到utf8()` before passing; call `编码_utf8到gb2312()` before displaying return |
| Props structs | All defaults use original command with `0`; to set fields use `_p` suffix command with Props variable |
| Struct pointers | Cannot use `取指针地址(variable)`; Easy Language struct memory layout differs from C |
| Struct arrays | Direct pass when parameter declared as array; "flat array address" parameter manually built with `申请内存` + `写到内存` |
| `_pad` members | Padding for alignment; do not delete or rename |
| Callbacks | Integer parameters; write `到数值(&subroutine)`; pass `0` for no callback. Signatures in `binding/e/dll/ec/回调参考.md` |
| Pass-by-value struct params | Expanded to `paramname_fieldname` |
| Return-by-value structs | 8-byte long int return (low 32 bits = first field); others via first parameter `返回值` |

Struct memory layout and manual construction in `binding/e/dll/layout_check/易语言内存结构与编写注意事项.md`.

### Unavailable Commands

cdecl callbacks (e.g., `hiyui_anim_exec_fn`) cannot be implemented via Easy Language subroutines; related commands not generated; see `binding/e/dll/ec/未生成命令.md`. Use `hiyui_anim_start_to` instead for animations.

### Native LVGL

Commands starting with `lv_` call LVGL functions in DLL directly; see [Native LVGL Interop](/en/languages/native-lvgl).

## Component Gallery

| Project | Location | Based On |
| --- | --- | --- |
| Object-oriented version | `binding/e/ecom/demo` | `hiyui-ecom.ec` |
| Direct binding version | `binding/e/dll/demo` | `hiyui-c.ec` |

Both galleries contain 8 groups of 55 component pages corresponding one-to-one with C gallery. Restore and run:

```text
TextECode.exe restore 画廊.eproject 画廊.e
```

Open `画廊.e` in Easy Language, static compile, place x86 `hiyui-c.dll` in exe directory. Object-oriented version also needs `res/`, `xml/` directories copied from `binding/e/dll/demo/`.

## Limitations

- 32-bit only.
- 64-bit integers stored as double in Easy Language; precision lost above 2^53.
- Gallery lacks language packs, video page, and some advanced features; see each demo README for specifics.

## Regenerate Direct Binding Module

```bash
py scripts/export.py e
```

`src/`, `README.md`, `未生成命令.md`, `回调参考.md` in `binding/e/dll/ec` are script-generated; do not edit manually.

## ComboChart

`组合图_HIY` supports lines, curves, grouped bars and dual Y axes. `创建` uses defaults. For `创建配置`, call `初始化属性` before editing fields. Use `初始化系列` and `初始化坐标轴` for series and axes. Object-oriented methods accept Easy Language text and convert its encoding.

Create a three-category chart:

```text
.局部变量 图表, 组合图_HIY
.局部变量 属性, hiyui_combo_chart_props_t

图表.初始化属性 (属性)
属性.point_count = 3
图表.创建配置 (父容器, 属性)
图表.添加系列 ("销量", #HIYUI_DEFAULT, #HIYUI_COMBO_SERIES_BAR, 假, 假)
图表.添加系列 ("趋势", #HIYUI_DEFAULT, #HIYUI_COMBO_SERIES_CURVE, 假, 假)
```

`添加系列配置` exposes all series styles. `置系列可见`, `置系列名` and `绑定系列名` control series. `置Y轴配置` and `置右轴配置` replace complete axis configuration. `置轴标题`, `置轴单位` and their binding methods set axis text. `置视口` uses a zero-based first category; `显示全部` restores the full viewport. Empty arrays passed to `置数据` clear a series; `#HIYUI_CHART_POINT_NONE` denotes missing values.

`绑定选择(callback, userData, destroyCallback)` returns an event handle, or `0` on failure. Wrap it with `事件句柄_HIY.绑定句柄` and keep that object alive. `解绑` detaches; `销毁` releases the handle. Pass `0` when no user-data cleanup callback is needed. The selection callback receives three integers: zero-based category index, tri-state lock value and user data. Only `#HIYUI_BOOL_TRUE` means locked.

For direct DLL binding, call `hiyui_combo_chart_props_init_p`, `hiyui_combo_series_init_p` or `hiyui_combo_axis_init_p` before the matching `_p` configuration command. Convert input text to UTF-8. See [ComboChart](/en/widgets/advanced#combochart).

## Related Pages

- [C Binding](/en/languages/c)
- [Native LVGL Interop](/en/languages/native-lvgl)
- [C API Reference](/en/bindings/c/)
