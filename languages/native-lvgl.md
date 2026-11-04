---
title: 原生 LVGL 互操作
---

# 原生 LVGL 互操作

已有的 LVGL 组件可以直接放进 Hiy-UI 界面，不需要改写。`hiyui-c` 运行库导出全部 `lv_` 函数，组件代码用 SDK 自带的头文件重新编译即可。

## 接入 C 组件

链接 `hiyui::lvgl_native`，它会带上 LVGL 头文件和 `hiyui::c`：

```cmake
find_package(hiyui-c CONFIG REQUIRED)
add_library(my_component SHARED my_component.c)
target_link_libraries(my_component PRIVATE hiyui::lvgl_native)
```

组件按普通 LVGL 方式编写：

```c
#include <lvgl.h>

lv_obj_t *my_widget_create(lv_obj_t *parent) {
  lv_obj_t *obj = lv_obj_class_create_obj(&my_widget_class, parent);
  lv_obj_class_init_obj(obj);
  return obj;
}
```

在应用里挂到 Hiy-UI 容器下，再转换为组件句柄：

```c
lv_obj_t *obj = my_widget_create(hiyui_wdg_raw(container));
hiyui_widget_t *widget = hiyui_native_wrap(obj);
```

`hiyui_widget_t*` 和 `lv_obj_t*` 是同一个指针，可以混用。

| 函数 | 作用 |
| --- | --- |
| `hiyui_wdg_raw(widget)` | 组件句柄转为 `lv_obj_t*` |
| `hiyui_native_wrap(obj)` | `lv_obj_t*` 转为组件句柄；`NULL` 返回 `NULL` |
| `hiyui_native_event_code(code)` | LVGL 事件码转为 Hiy-UI 事件码 |

完整示例见 `test/package_consumer_native/`：独立组件 DLL、事件、删除回调。

## 接入 C++ 组件

C++ SDK 链接 `hiyui::lvgl`。用 `Widget(lv_obj_t*)` 包装已有对象，`raw()` 取回指针。

## 规则

| 规则 | 原因 |
| --- | --- |
| 只链接一份 LVGL | 不要再链接官方 LVGL、第二份 `hiyui-c` 或带 LVGL 的 Hiy-UI 静态库，否则会出现两套互不相通的对象树 |
| 用 SDK 自带的 LVGL 头文件编译 | SDK 中的 LVGL 结构体与官方版本有差异，用官方头文件编译会读错字段 |
| 不初始化 LVGL | `lv_init`、显示、输入、tick 和主循环都由 Hiy-UI 管理 |
| 在 UI 线程调用 | `lv_` 函数和 `hiyui_` 函数一样只能在 UI 线程调用 |
| 卸载 DLL 前清理 | 先销毁 DLL 创建的对象，解除回调、字体和图片引用 |

运行库与 SDK 是否匹配，可以比较 `hiyui_c_interface_fingerprint()` 与 SDK `manifest.json` 中的 `interface.fingerprint`。两者不同时不能混用。

## 其他语言

| 语言 | 入口 | 说明 |
| --- | --- | --- |
| Go | `hiyui-go/hiyui/lv` | 调用 `lv.Load()` 后使用，与 `hiyui` 包共用同一份运行库；指针参数为 `unsafe.Pointer`，回调参数传 `0`，数据符号是地址变量 |
| 易语言 | `@DLL.ecode` 中 `lv_` 开头的命令 | 指针参数为整数型；数据符号和按值传结构体的函数未生成，见 `binding/e/dll/ec/未生成命令.md` |
| 其他 | `hiyui-c` 导出表 | 所有 `lv_` 函数和数据按名称导出，可用任意 FFI 绑定 |

Go 使用内嵌运行库（解压到临时目录）时，与按名称链接 `hiyui-c.dll` 的组件 DLL 会各自加载一份运行库。这种情况下，把运行库放在程序目录，用固定文件名加载。

## 限制

- 类描述、字体等数据符号的导入只在 Windows x64 上验证过，x86 未验证。
- `_lv_` 开头的私有函数和 NanoVG 内部函数不导出。

## 相关页面

- [SDK 打包与接入](/guide/sdk)
- [C 绑定](/languages/c)
- [C API 参考](/bindings/c/)
