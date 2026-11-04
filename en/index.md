---
title: Hiy-UI
---

# Hiy-UI

C++20 UI library based on LVGL 9. Write UI in C++, run the same code on desktop, Android, browser, and Linux small-screen devices.

```cpp
VBox{.padding = 16, .gap = 8}(
  Label({.text = "Hiy-UI"}),
  Button({.text = "OK"}).onClick([] { save(); })
);
```

## Get Started

1. [Overview](/en/guide/introduction): Basic concepts and supported platforms
2. [Quick Start](/en/guide/quick-start): Run your first window
3. [Widget Syntax](/en/core/syntax-design): Three ways to write UI with `{}`, `()`, `.method()`
4. [Layout Widgets](/en/widgets/layout): Arrange widgets

See component pages, styling, window, and other sections as needed. Full API reference at [API Reference](/en/api-reference/).

## C++ Gallery

`test/demo/component_gallery/` showcases all widgets. Each widget has one page with source code in `pages/`. See [Quick Start](/en/guide/quick-start#run-the-c-gallery) for build instructions.
