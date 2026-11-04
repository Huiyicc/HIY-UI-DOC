---
title: 调试工具
---

# 调试工具

显示组件边框、帧率和内存占用，用于排查布局和性能问题。

```sh
cmake -B build -DHIYUI_DEBUG_OUTLINE=ON -DHIYUI_DEBUG_PERF=ON -DHIYUI_DEBUG_MEM=ON
DEBUG=1 ./app
```

## 编译选项

三项功能都需要在构建时打开，默认关闭。关闭的功能不会编入程序，对应的函数不起作用。

| CMake 选项 | Android `local.properties` | 默认值 | 功能 |
| --- | --- | --- | --- |
| `HIYUI_DEBUG_OUTLINE` | `hiyui.debugOutline=true` | `OFF` | 组件边框 |
| `HIYUI_DEBUG_PERF` | `hiyui.debugPerf=true` | `OFF` | 帧率、渲染耗时、CPU 占用 |
| `HIYUI_DEBUG_MEM` | `hiyui.debugMem=true` | `OFF` | 内存占用和峰值 |

浏览器构建不支持性能和内存监视器。

## 组件边框

为所有组件（包括弹出层）画 1px 红色边框：

```cpp
#include <hiyui/misc/debug.h>

hiyui::setComponentOutline(true);
```

| 函数 | 返回 | 说明 |
| --- | --- | --- |
| `setComponentOutline(enabled)` | `void` | 打开或关闭边框，运行时立即生效 |
| `componentOutline()` | `bool` | 当前是否打开；未编入时始终为 `false` |

启动时环境变量 `DEBUG=1` 会自动打开边框。XML 模块中的 `setXmlDebugOutline()`、`xmlDebugOutline()` 与上面两个函数作用相同。

## 性能与内存监视器

编入后程序启动时自动显示，不需要调用函数，也不受 `DEBUG` 环境变量控制。

| 监视器 | 位置 | 内容 |
| --- | --- | --- |
| 性能 | 右下角 | 帧率、渲染耗时、CPU 占用 |
| 内存 | 左下角 | 本进程内存占用和峰值，每 300ms 刷新；无法读取时显示 `RSS n/a` |

CPU 占用在 Windows 和 Linux 桌面上是整机占用。在 Android 上是本进程占用，单核满载为 100%，超过 100% 时显示 100%。

## 相关页面

- [Application](/core/application)
- [编译参数](/build/options)
