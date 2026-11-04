---
title: Quick Start
---

# Quick Start

## Setup

- CMake 3.20 or higher
- Compiler supporting C++20
- Initialize submodules:

```bash
git submodule update --init --recursive
```

On Linux, also install SDL3 system dependencies. See [Build Overview](/en/build/#linux-system-dependencies).

## Your First Window

```cpp
#include <hiyui/hiyui.h>

using namespace hiyui;

class DemoApp final : public Application {
  void setup() override {
    auto &window = createWindow("Demo", {640, 480});

    VBox root({.padding = 16, .gap = 8});
    root.init(window).fill();

    Label({.text = "Hiy-UI"}).init(root);
    Button({.text = "Close"}).init(root).onClick([this] { quit(); });

    window.root(std::move(root));
  }
};

int main() { return DemoApp{}.run(); }
```

`run()` calls `setup()` first to build the UI, then enters the main loop. Returns when `quit()` is called or all windows are closed.

## Add to Your Project

Place the repo in your project and link `hiyui-static`:

```cmake
add_subdirectory(third_party/hiyui)

add_executable(my_app main.cpp)
target_link_libraries(my_app PRIVATE hiyui-static)
```

Icon fonts are built in. For pre-built SDKs, see [SDK Packaging and Integration](/en/guide/sdk).

## Run the C++ Gallery

The gallery shows all widgets and is convenient for looking up APIs:

```bash
cmake -S test -B build
cmake --build build --target demo_component_gallery
```

Multi-config generators like Visual Studio and Xcode also need `--config Debug`. Source code is in `test/demo/component_gallery/`, with one page per widget in `pages/`.

## Next Steps

| Want to | See |
| --- | --- |
| Learn `{}`, `()`, `.method()` syntax | [Widget Syntax](/en/core/syntax-design) |
| Arrange widgets | [Layout Widgets](/en/widgets/layout) |
| Change colors, corners, shadows | [Styling](/en/styling/overview) |
| Adapt to different screen widths | [Responsive Layout](/en/core/responsive) |
| Enable or disable features | [Build Options](/en/build/options) |
