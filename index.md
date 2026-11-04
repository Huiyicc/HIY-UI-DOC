---
title: Hiy-UI
---

# Hiy-UI

基于 LVGL 9 的 C++20 UI 库，一份代码运行在桌面、Android、浏览器和 Linux 小屏设备上。

```cpp
VBox{.padding = 16, .gap = 8}(
  Label({.text = "Hiy-UI"}),
  Button({.text = "确定"}).onClick([] { save(); })
);
```

## 从这里开始

1. [概览](/guide/introduction)：基本概念和支持平台
2. [快速开始](/guide/quick-start)：运行第一个窗口
3. [组件语法](/core/syntax-design)：`{}`、`()`、`.method()` 三种写法
4. [布局](/widgets/layout)：排列组件

之后按需要查看组件、样式、窗口等章节。完整接口见 [API 参考](/api-reference/)。

## 组件画廊

`test/demo/component_gallery/` 展示全部组件，每个组件一页，源码在 `pages/` 下。构建方式见 [快速开始](/guide/quick-start#运行组件画廊)。
