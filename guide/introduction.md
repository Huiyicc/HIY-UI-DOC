---
title: 概览
---

# 概览

Hiy-UI 是基于 LVGL 9 的 C++20 UI 库。用 C++ 写界面，同一份代码运行在桌面、Android、浏览器和 Linux 小屏设备上。

```cpp
VBox{.padding = 16, .gap = 8}(
  Label({.text = "Hiy-UI"}),
  Button({.text = "确定"}).onClick([] { save(); })
);
```

## 三种写法

| 写法 | 用途 | 例子 |
| --- | --- | --- |
| `{}` | 设置初始属性 | `Button({.text = "确定"})` |
| `()` | 放入子组件 | `VBox{}(title, content)` |
| `.method()` | 绑定事件、运行时修改 | `.onClick(save)` |

详见 [组件语法](/core/syntax-design)。

## 支持平台

| 后端 | 平台 |
| --- | --- |
| `SDL` | Windows、Linux、macOS、Android |
| `FBDEV` | Linux framebuffer 设备 |
| `EMSCRIPTEN` | 浏览器 |
| `CUSTOM` | 自己实现平台接口 |

MCU/RTOS 后端 `EMBEDDED` 尚未提供。选择方式见 [编译参数](/build/options)。

## 基本对象

| 对象 | 作用 |
| --- | --- |
| `Application` | 程序入口，管理主循环和窗口 |
| `Window` | 窗口，挂载根组件 |
| `Widget` | 所有组件的基类 |
| `Props` | 组件的初始属性，用 `{}` 填写，每个字段都有默认值 |
| `Container` | 可以放子组件的组件 |
| `Ref<T>` | 指向已挂载组件的引用，组件销毁后自动变为空 |

组件挂载后由父组件管理，C++ 对象析构不会删除界面上的组件。需要在回调里访问组件时使用 `Ref<T>`，见 [Container 与 Ref](/core/container-ref)。

## 构建界面的方式

| 方式 | 适合 | 页面 |
| --- | --- | --- |
| C++ | 全部场景 | [组件](/widgets/layout) |
| XML | 界面与代码分离、热重载 | [XML 布局](/xml/quick-start) |
| HTML | 展示网页风格的内容 | [HTML 布局](/core/html-layout) |
| C / Go / 易语言 | 其他语言调用 | [语言绑定](/languages/) |

## 目录

| 路径 | 内容 |
| --- | --- |
| `include/hiyui` | C++ 头文件 |
| `src` | 库实现 |
| `binding` | C、Go、易语言绑定 |
| `test/demo/component_gallery` | 组件画廊，展示全部组件 |

## 下一步

[快速开始](/guide/quick-start)：构建并运行第一个窗口。
