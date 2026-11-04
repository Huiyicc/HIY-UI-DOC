---
title: 平台适配层
---

# 平台适配层

PAL 统一各平台的显示、输入、剪贴板、文件读写和 DPI。头文件为 `<hiyui/platform/pal.h>`。

```cpp
if (pal::caps().hasWindowManager) showWindowButtons();
pal::setClipboardText("已复制");
int px = scaled(16);   // 16 逻辑像素对应的屏幕像素
```

## 后端

用 `HIYUI_BACKEND` 选择平台，用 `HIYUI_RENDER_BACKEND` 选择渲染方式（软件、OpenGL ES 等）。

| 后端 | 平台 |
| --- | --- |
| `SDL` | Windows、Linux、macOS、Android |
| `FBDEV` | Linux framebuffer 加 evdev 输入；只支持软件渲染，默认使用点阵字体 |
| `EMSCRIPTEN` | 浏览器 |
| `CUSTOM` | 自己实现平台接口 |
| `EMBEDDED` | MCU/RTOS，尚未提供，选择后配置阶段报错 |

依赖和配置见 [编译参数](/build/options)。

## 接口

| 函数 | 返回 | 说明 |
| --- | --- | --- |
| `pal::display()` | `DisplayBackend &` | 当前显示后端 |
| `pal::input()` | `InputBackend &` | 当前输入后端 |
| `pal::caps()` | `SystemCaps` | 平台能力 |
| `pal::run(tick)` | `void` | 主循环，反复调用 `tick`，`tick` 返回 `false` 时退出 |
| `pal::setClipboardText(text)` | `void` | 写入剪贴板，UTF-8；平台不支持时不做任何事 |
| `pal::getClipboardText()` | `std::string` | 读取剪贴板；平台不支持或剪贴板为空时返回空字符串 |
| `pal::readFileBytes(path, out, maxBytes)` | `bool` | 读取文件；超过 `maxBytes` 时只读取前面部分；失败返回 `false` |
| `pal::writeFileBytes(path, data, size)` | `bool` | 写入文件并覆盖原内容；失败返回 `false` |

`Application` 已经调用了 `pal::run()`，应用一般不需要直接调用。

## 平台能力

`SystemCaps` 字段：

| 字段 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `hasFilesystem` | `bool` | `true` | 可以访问文件 |
| `hasGpu` | `bool` | `false` | 支持 GPU 加速 |
| `hasTouch` | `bool` | `false` | 有触摸输入 |
| `hasWindowManager` | `bool` | `true` | 有桌面窗口管理器 |
| `renderBackend` | `RenderBackend` | `Software` | 当前渲染方式 |
| `defaultDpi` | `int` | `96` | 默认 DPI |
| `screenWidth` | `int` | `800` | 屏幕宽度，像素 |
| `screenHeight` | `int` | `600` | 屏幕高度，像素 |
| `dpiScale` | `float` | `1.0f` | 设备像素比 |

- FBDEV 和浏览器没有窗口管理器，不能最小化或最大化窗口。
- 窗口透明、系统模糊等能力通过 `pal::display().surfaceCapabilities` 查询。这是函数指针，平台不支持时为 `nullptr`，调用前先检查。
- 页面布局需要的内容尺寸、可用区域和输入方式，使用 [`layoutEnvironment()`](/core/responsive#环境查询) 查询。

## 缩放

组件尺寸使用逻辑像素，显示时乘以缩放比例。

| 函数 | 说明 |
| --- | --- |
| `systemDpiScale()` | 系统缩放：系统 DPI 除以 96 |
| `uiScale()` | 应用缩放，由 `Application::resolveContentScale()` 决定 |
| `dpiScale()` | 实际缩放，等于 `systemDpiScale() × uiScale()` |
| `scaled(px)`、`scaledF(px)` | 逻辑像素转屏幕像素 |
| `unscaled(px)` | 屏幕像素转逻辑像素 |
| `scaledLine(px)` | 线宽转屏幕像素，至少为 `1` |
| `queryScreenInfo(index)` | 屏幕分辨率、工作区大小和缩放比例；`index` 默认为 `-1`，表示主屏幕 |

`queryScreenInfo()` 只在 SDL 和 FBDEV 上返回实际值，其他平台返回默认值。重写 `resolveContentScale()` 可以根据屏幕大小放大界面，见 [Application](/core/application)。

## 相关页面

- [编译参数](/build/options)
- [响应式布局](/core/responsive)
- [Application](/core/application)
