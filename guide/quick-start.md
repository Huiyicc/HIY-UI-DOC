---
title: 快速开始
---

# 快速开始

## 准备

- CMake 3.20 或更高
- 支持 C++20 的编译器
- 初始化子模块：

```bash
git submodule update --init --recursive
```

Linux 还需要安装 SDL3 的系统依赖，见 [编译总览](/build/#linux-系统依赖)。

## 第一个窗口

```cpp
#include <hiyui/hiyui.h>

using namespace hiyui;

class DemoApp final : public Application {
  void setup() override {
    auto &window = createWindow("Demo", {640, 480});

    VBox root({.padding = 16, .gap = 8});
    root.init(window).fill();

    Label({.text = "Hiy-UI"}).init(root);
    Button({.text = "关闭"}).init(root).onClick([this] { quit(); });

    window.root(std::move(root));
  }
};

int main() { return DemoApp{}.run(); }
```

`run()` 先调用 `setup()` 创建界面，再进入主循环。调用 `quit()` 或关闭所有窗口后返回。

## 接入项目

把仓库放到项目里，链接 `hiyui-static`：

```cmake
add_subdirectory(third_party/hiyui)

add_executable(my_app main.cpp)
target_link_libraries(my_app PRIVATE hiyui-static)
```

图标字体已内置。使用预编译 SDK 的方式见 [SDK 打包与接入](/guide/sdk)。

## 运行组件画廊

画廊展示全部组件，适合边看边查 API：

```bash
cmake -S test -B build
cmake --build build --target demo_component_gallery
```

Visual Studio、Xcode 等多配置生成器还需加 `--config Debug`。源码在 `test/demo/component_gallery/`，每个组件一页，放在 `pages/` 下。

## 下一步

| 想做什么 | 看哪里 |
| --- | --- |
| 了解 `{}`、`()`、`.method()` 写法 | [组件语法](/core/syntax-design) |
| 排列组件 | [布局](/widgets/layout) |
| 改颜色、圆角、阴影 | [样式](/styling/overview) |
| 适配不同屏幕宽度 | [响应式布局](/core/responsive) |
| 打开或关闭某项功能 | [编译参数](/build/options) |
