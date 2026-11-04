---
title: 语言绑定
---

# 语言绑定

除 C++ 外，Hiy-UI 可以通过 `hiyui-c` 运行库在其他语言中使用。

| 语言 | 方式 | 平台 | 页面 |
| --- | --- | --- | --- |
| C | 链接 `hiyui-c` | 与 C++ 相同 | [C 绑定](/languages/c) |
| Go | 动态加载 `hiyui-c.dll`，不需要 cgo | Windows amd64 | [Go 绑定](/languages/go) |
| 易语言 | 模块调用 `hiyui-c.dll` | Windows x86 | [易语言绑定](/languages/e) |
| 其他 | 任意 FFI 按名称调用 `hiyui-c` 导出函数 | 与 C 相同 | [C API 参考](/bindings/c/) |

所有绑定共用同一套 C 接口，组件、样式、事件的行为与 C++ 相同。C++ 文档中的 Props 默认值、限制和生命周期规则同样适用。

## 检查运行库

运行库包含哪些功能取决于构建选项。使用可选功能前先查询：

```c
uint64_t caps = hiyui_c_capabilities();
if (caps & HIYUI_C_CAP_HTML_LAYOUT) {
  /* 可以使用 HTML 布局 */
}
```

Go 对应 `ui.Capabilities() & ui.CapHtmlLayout`。功能位的完整列表见 [C 绑定 · 版本与功能查询](/languages/c#版本与功能查询)。

C 头文件和运行库必须来自同一次构建。

## 混用原生 LVGL

所有绑定都可以直接调用运行库中的 `lv_` 函数，把已有 LVGL 组件放进界面，见 [原生 LVGL 互操作](/languages/native-lvgl)。
