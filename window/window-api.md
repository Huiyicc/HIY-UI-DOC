---
title: 窗口创建与配置
---

# 窗口创建与配置

在 `Application::setup()` 中调用 `createWindow()` 创建窗口。窗口归 `Application` 所有。

```cpp
auto &window = createWindow({.title = "Editor", .width = 1024, .height = 720});
window.root(EditorView{});
```

## WindowProps

| 字段 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `title` | `const char *` | `"Hiy-UI"` | 标题，UTF-8 |
| `width` | `int` | `800` | 宽度，像素 |
| `height` | `int` | `600` | 内容区高度，像素；无边框窗口的标题栏和菜单栏另外加高 |
| `borderless` | `bool` | `false` | 无边框窗口，见 [无边框窗口](/window/borderless) |
| `resizable` | `bool` | `true` | 允许拖动改变大小 |
| `shadow` | `bool` | `true` | 窗口阴影；仅无边框窗口 |
| `x`、`y` | `int` | `-1` | 初始位置，像素；`-1` 居中 |
| `titleBar` | `TitleBarProps` | `{}` | 标题栏；仅无边框窗口 |
| `enterAnimation` | `WindowAnimation` | `{}` | 打开动画 |
| `exitAnimation` | `WindowAnimation` | `{}` | 关闭动画 |
| `menuBar` | `MenuBarProps` | `{}` | 菜单栏样式；仅桌面无边框窗口 |
| `initiallyHidden` | `bool` | `false` | 创建后保持隐藏，直到调用 `show()`；仅桌面端 |
| `background` | `WindowBackground` | `{}` | 窗口背景，见 [窗口背景](#窗口背景) |

FBDEV 后端使用设备分辨率。

### WindowAnimation

| 字段 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `type` | `WindowAnimationType` | `None` | 动画类型 |
| `duration` | `uint32_t` | `0` | 时长，毫秒；`0` 使用主题默认值 |
| `easing` | `Ease` | `Ease::InOut` | 缓动曲线 |

| `WindowAnimationType` 值 | 说明 |
| --- | --- |
| `None` | 无动画 |
| `Fade` | 淡入淡出 |
| `Scale` | 从中心缩放 |
| `ElasticScale` | 从中心弹性缩放 |
| `Flip3D` | 3D 翻页 |

## 运行时方法

| 方法 | 返回 | 说明 |
| --- | --- | --- |
| `root(Widget &&tree)` | `void` | 把组件树放进内容区并填满 |
| `title(const char *)` | `Window &` | 设置标题；`nullptr` 为空标题 |
| `title(const LocalizedText &)` | `Window &` | 设置可翻译的标题，切换语言时自动更新 |
| `size(w, h)` | `Window &` | 设置尺寸；`h` 为内容区高度 |
| `position(x, y)` | `Window &` | 设置位置 |
| `resizable(bool)` | `Window &` | 是否允许改变大小 |
| `show()`、`hide()` | `void` | 显示、隐藏 |
| `minimize()`、`maximize()`、`restore()` | `void` | 最小化、最大化、还原；仅桌面端 |
| `close()` | `void` | 关闭；有关闭动画时动画结束后销毁 |
| `onCloseRequest(handler, handle)` | `Window &` | 关闭前回调，参数为 `WindowCloseEvent &`；可多次绑定 |
| `requestBack()` | `bool` | 执行一次返回操作，见 [返回请求](/window/multi-window#返回请求) |
| `menu(items)` | `Window &` | 设置菜单栏，见 [应用菜单栏](/window/borderless#应用菜单栏) |
| `background(WindowBackground)` | `Window &` | 更换窗口背景；`{}` 恢复主题背景 |
| `backgroundMode()` | `WindowBackgroundMode` | 实际使用的背景模式 |
| `isShown()`、`isMaximized()`、`isResizable()`、`isBorderless()` | `bool` | 查询窗口状态 |

## 关闭确认

在回调中调用 `cancel()` 阻止关闭，用户确认后再调用 `close()`：

```cpp
window.onCloseRequest([](WindowCloseEvent &request) {
  if (hasUnsavedChanges()) {
    request.cancel();
    showSaveDialog();
  }
});
```

任一回调调用了 `cancel()`，窗口就保留。

## 标题国际化

```cpp
window.title(tr("app.window.title", "设置"));
```

语言包注册见 [国际化](/core/i18n)。

## 窗口背景

```cpp
auto &window = createWindow({
  .title = "Editor",
  .background = {.mode = WindowBackgroundMode::SystemBlur},
});
```

| `WindowBackground` 字段 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `image` | `BgImage` | `{}` | 背景图，仅 `Content` 模式；为空时使用主题背景色 |
| `blur` | `Backdrop` | `{.opacity = 255}` | 背景图的模糊；半径为逻辑像素，`HIYUI_NONE_INT` 使用主题半径，`0` 不模糊 |
| `overlay` | `Overlay` | `{}` | 覆盖在背景上的颜色；不设置时图片和系统模糊使用主题颜色，透明模式不覆盖 |
| `mode` | `WindowBackgroundMode` | `Content` | 背景模式 |

| `WindowBackgroundMode` 值 | 说明 |
| --- | --- |
| `Content` | 主题背景色或背景图 |
| `Transparent` | 透明，可看到窗口后面的内容；不支持时使用主题背景色 |
| `SystemBlur` | 由系统模糊窗口后面的内容；不支持时使用主题背景色 |

`Transparent` 和 `SystemBlur` 只在桌面端可用，会忽略 `image` 和 `blur`。

| 系统 | `SystemBlur` |
| --- | --- |
| Windows 10、11 | 支持 |
| Windows 7 | 开启 Aero 时支持 |
| Windows 8、8.1 | 不支持 |
| macOS | 支持 |
| Linux X11 | 合成器支持模糊时可用 |
| Linux Wayland | 不支持，透明可用 |

系统设置或窗口状态可能让模糊暂时不显示，`backgroundMode()` 只表示请求是否成功。

背景图的文件路径会被复制；使用图片描述符时，像素数据须保持有效，直到背景被替换或窗口销毁。

哨兵值见 [常量与哨兵值](/core/constants)。

## 底层对象

| 方法 | 返回 | 说明 |
| --- | --- | --- |
| `display()` | `_lv_display_t *` | LVGL 显示对象 |
| `screenActive()` | `lv_obj_t *` | 本窗口的 LVGL 屏幕对象；窗口创建失败时为 `nullptr` |
| `sdlWindow()` | `SDL_Window *` | SDL 窗口；非 SDL 后端为 `nullptr` |

## 相关页面

- [无边框窗口](/window/borderless)
- [多窗口](/window/multi-window)
- [Application](/core/application)
