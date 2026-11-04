---
title: 系统托盘
---

# 系统托盘

在桌面通知区或菜单栏显示应用图标，响应点击并弹出菜单。

```cpp
#include <hiyui/platform/system_tray.h>

auto tray = SystemTray::create(window, {.tooltip = "App"});
tray->setMenu({
  {.text = "显示", .iconCodepoint = HIYUI_ICON_VISIBILITY, .action = [](MenuContext &) {}},
  {.separator = true},
  {.text = "退出", .action = [](MenuContext &) {}},
});
```

托盘由返回的 `std::unique_ptr` 持有，需要一直保存到不再使用托盘为止。

## Props 参数表

| 字段 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `tooltip` | `const char *` | `nullptr` | 鼠标悬停提示 |
| `icon` | `TrayIcon` | `TrayIcon::Self` | 图标来源 |
| `iconSrc` | `const lv_image_dsc_t *` | `nullptr` | ARGB8888 图像，`icon` 为 `Custom` 时使用 |
| `iconSize` | `int` | `0` | 图标边长，物理像素；`0` 使用系统小图标尺寸 |

`tooltip` 和 `iconSrc` 只在创建时读取。

| `TrayIcon` 值 | 说明 |
| --- | --- |
| `None` | 不显示图标 |
| `Self` | 程序自身的图标 |
| `Custom` | `iconSrc` 指定的图像 |

## 运行时方法表

| 方法 | 返回 | 说明 |
| --- | --- | --- |
| `create(window, props)` | `std::unique_ptr<SystemTray>` | 创建托盘；也接受 `lv_display_t*`，另有接收 `ImageBuffer` 图标的重载 |
| `valid()` | `bool` | 平台支持且创建成功 |
| `onLeftClick(f)` | `SystemTray &` | 左键单击 |
| `onRightClick(f)` | `SystemTray &` | 右键单击；设置了菜单时不触发 |
| `onDoubleClick(f)` | `SystemTray &` | 左键双击 |
| `onMiddleClick(f)` | `SystemTray &` | 中键单击 |
| `onMessageClick(f)` | `SystemTray &` | 点击气泡通知，回调无参数 |
| `setMenu(items)` | `SystemTray &` | 设置右键菜单，`items` 为 `std::vector<ContextMenuItem>` |
| `setMenuMaxHeight(h)` | `SystemTray &` | 菜单最大高度；`0` 为屏幕工作区高度的 70% |
| `setIcon(icon, src)` | `void` | 更换图标；`None` 移除图标；另有接收 `ImageBuffer` 的重载 |
| `setTooltip(text)` | `void` | 更换提示 |
| `showMessage(title, text, icon, timeoutMs)` | `void` | 显示系统气泡通知；`icon` 默认 `TrayMessageIcon::Info`，`timeoutMs` 为 `0` 时显示 10 秒 |

点击回调的签名是 `void(int32_t screenX, int32_t screenY)`，坐标为桌面坐标。`ContextMenuItem` 定义在 `<hiyui/widget/context_menu.h>`。

| `create()` 结果 | 情况 |
| --- | --- |
| `nullptr` | 宿主无效，或取不到宿主窗口 |
| `valid()` 为 `false` | 平台没有系统托盘；所有方法调用无效果 |

`ImageBuffer` 图标须为有效的 ARGB8888 缓冲，否则按无图标创建；像素在创建时复制。

## 菜单

菜单由右键打开。弹出菜单不会显示或隐藏主窗口；窗口隐藏时也能打开菜单。显示、隐藏窗口在回调或菜单项中自行处理。

| 平台 | 菜单样式 | 支持 | 不支持 |
| --- | --- | --- | --- |
| macOS | 系统菜单 | 文字、分隔线、禁用、子菜单、`iconCodepoint`、`accelerator`（`primary` 显示为 Command） | `iconSrc`、`shortcut` |
| Linux | 由桌面环境绘制 | 文字、分隔线、禁用、子菜单、`iconCodepoint`（16px 灰色）、`action` | `iconSrc`、`shortcut`；`accelerator` 是否显示由桌面环境决定 |
| 其他 | Hiy-UI 绘制 | 全部字段，跟随主题和 DPI | |

Linux 桌面环境不显示菜单时，改用 Hiy-UI 绘制的菜单。Linux 上菜单项回调收到的 `MenuContext` 没有关联组件。

菜单使用托盘所属显示器的字体和缩放，不出现在任务栏中。托盘所属的窗口销毁后，菜单不再弹出。

## 平台要求

| 平台 | 要求 |
| --- | --- |
| Linux | 会话总线上要有 StatusNotifierWatcher。GNOME 需要安装 AppIndicator 扩展，否则 `valid()` 为 `false` |
| 没有系统托盘的平台 | `valid()` 为 `false` |

托盘图标是系统资源，不跟随主题变化。

## 相关页面

- [多窗口](/window/multi-window)
- [无边框窗口](/window/borderless)
