---
title: Application
---

# Application

程序入口。派生一个子类，在 `setup()` 里创建窗口和界面，然后在 `main()` 里调用 `run()`。

```cpp
class App final : public Application {
  void setup() override {
    auto &window = createWindow({.title = "Settings", .width = 800, .height = 600});
    window.root(VBox({.padding = 16})(Label({.text = "Ready"})));
  }
};

int main() { return App{}.run(); }
```

## 头文件

`#include <hiyui/hiyui.h>`

## 方法

| 方法 | 返回 | 说明 |
| --- | --- | --- |
| `run()` | `int` | 调用 `setup()` 后进入主循环；调用 `quit()` 或所有窗口关闭后返回。正常退出返回 `0`，FBDEV 启动失败或事件处理异常返回 `1` |
| `quit()` | `void` | 请求退出主循环 |
| `current()` | `Application *` | 当前应用实例 |
| `setup()` | `void` | 由子类实现，在主循环开始前调用一次 |
| `createWindow(title, size)` | `Window &` | 创建窗口；窗口由 `Application` 持有和销毁 |
| `createWindow(WindowProps)` | `Window &` | 同上，传入完整窗口属性 |
| `navigate(target, transition)` | `void` | 切换到目标窗口并记录历史；默认 `Transition::SlideLeft` |
| `goBack(transition)` | `void` | 返回上一个窗口；默认 `Transition::SlideRight` |
| `resolveContentScale(const ScreenInfo &)` | `float` | 由子类按需重写，返回内容缩放倍率；默认 `1.0` |

一个进程只创建一个 `Application`。`WindowProps` 字段见 [创建与配置](/window/window-api)。

## Transition

| 值 | 说明 |
| --- | --- |
| `None` | 直接切换 |
| `SlideLeft` | 从右向左滑入 |
| `SlideRight` | 从左向右滑入 |
| `SlideUp` | 从下向上滑入 |
| `SlideDown` | 从上向下滑入 |
| `Fade` | 淡入淡出 |

## 屏幕缩放

重写 `resolveContentScale()` 可以按屏幕大小放大界面。返回值限制在 `1.0`–`2.0`，在加载字体前以及 DPI 变化或窗口移到其他屏幕时调用。

```cpp
float resolveContentScale(const ScreenInfo &screen) override {
  return screen.workW >= 2560 ? 1.25f : 1.0f;
}
```

| `ScreenInfo` 字段 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `displayIndex` | `int` | `0` | 显示器序号 |
| `physW`、`physH` | `int` | `0` | 屏幕分辨率，物理像素 |
| `workW`、`workH` | `int` | `0` | 去掉任务栏后的工作区尺寸，物理像素 |
| `dpr` | `float` | `1.0f` | 系统 DPI 缩放倍率 |

## 相关页面

- [快速开始](/guide/quick-start)
- [创建与配置](/window/window-api)
- [多窗口](/window/multi-window)
