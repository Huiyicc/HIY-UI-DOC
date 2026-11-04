---
title: 无边框窗口
---

# 无边框窗口

去掉系统标题栏和边框，改用 Hiy-UI 绘制的标题栏。

```cpp
auto &window = createWindow({
  .title = "Player",
  .width = 900,
  .height = 560,
  .borderless = true,
});
```

`root()` 放入的内容始终在标题栏下方，不需要自己留出标题栏的位置。`width`、`height` 是内容区尺寸，窗口实际高度要加上标题栏和菜单栏。

拖动、边缘缩放、最大化和阴影由库处理。用 `hook::supportsBorderless()`（`<hiyui/platform/window_hook.h>`）查询当前平台是否支持，用 `Window::isBorderless()` 查询窗口是否创建成功。

## 标题栏

通过 `WindowProps::titleBar` 设置。

| `TitleBarProps` 字段 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `title` | `const char *` | `nullptr` | 标题；为空时使用窗口标题 |
| `iconMode` | `TitleBarIcon` | `Self` | 图标来源 |
| `iconSrc` | `const char *` | `nullptr` | 图标路径，`Custom` 模式使用 |
| `iconBytes` | `const uint8_t *` | `nullptr` | PNG 等图片数据，`Bytes` 模式使用；须在标题栏存在期间有效 |
| `iconByteSize` | `size_t` | `0` | `iconBytes` 的长度 |
| `iconSize` | `int` | `16` | 图标尺寸，逻辑像素 |
| `height` | `int` | `32` | 标题栏高度，像素 |
| `bg` | `uint32_t` | `HIYUI_DEFAULT` | 背景色，默认跟随主题 |
| `textColor` | `uint32_t` | `HIYUI_DEFAULT` | 文字色，默认跟随主题 |
| `fontSize` | `int` | `0` | 字号；`0` 使用主题字号 |
| `items` | `TitleBarItem` | `Default` | 显示哪些元素 |
| `layout` | `TitleBarLayout` | `PlatformDefault` | 按钮位置 |
| `buttonStyle` | `TitleBarButtonStyle` | `PlatformDefault` | 按钮外观 |
| `btnSize` | `int` | `24` | 窗口按钮尺寸，像素 |
| `transitionMs` | `int` | `150` | 按钮悬停过渡时长，毫秒 |
| `bottomShadow` | `bool` | `false` | 底部浅阴影 |

| `TitleBarIcon` 值 | 说明 |
| --- | --- |
| `None` | 不显示图标 |
| `Self` | 使用程序自身图标；平台不支持时不显示 |
| `Custom` | 使用 `iconSrc` |
| `Bytes` | 使用 `iconBytes` |

| `TitleBarItem` 值 | 说明 |
| --- | --- |
| `Title` | 标题 |
| `Min` | 最小化按钮 |
| `Max` | 最大化按钮 |
| `Close` | 关闭按钮 |
| `Default` | 全部显示 |

`TitleBarItem` 可以用 `|` 组合，例如 `TitleBarItem::Title | TitleBarItem::Close`。

| `TitleBarLayout` 值 | 说明 |
| --- | --- |
| `PlatformDefault` | 按当前平台决定 |
| `Right` | 标题在左，最小化、最大化、关闭按钮在右 |
| `Left` | 关闭、最小化、最大化按钮在左，图标和标题居中 |

| `TitleBarButtonStyle` 值 | 说明 |
| --- | --- |
| `PlatformDefault` | Apple 平台的 `Left` 布局使用 macOS 红黄绿按钮，其他情况使用普通按钮 |
| `Standard` | 普通按钮 |
| `MacOS` | macOS 红黄绿按钮 |

在任何平台上使用 macOS 风格：

```cpp
auto &window = createWindow({
  .title = "Preview",
  .borderless = true,
  .titleBar = {.layout = TitleBarLayout::Left, .buttonStyle = TitleBarButtonStyle::MacOS},
});
```

XML 中对应 `titleBarLayout` 和 `titleBarButtonStyle` 属性，见 [XML 窗口](/xml/quick-start#xml-窗口)。

## 应用菜单栏

用 `Window::menu()` 设置菜单，`WindowProps::menuBar` 设置样式。只在桌面无边框窗口生效。

```cpp
window.menu({
  {.text = "文件", .children = {
    {.text = "新建", .action = [](MenuContext &) { newFile(); },
     .accelerator = {.sdlKey = 'n', .primary = true}},
    {.separator = true},
    {.text = "退出", .action = [](MenuContext &) { quitApp(); }},
  }},
});
```

再次调用 `menu()` 整体替换菜单，传入空列表清除菜单。

| `MenuBarItem` 字段 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `text` | `const char *` | `nullptr` | 文字 |
| `iconCodepoint` | `uint32_t` | `0` | 图标码点；`0` 无图标 |
| `iconStyle` | `FontIconStyle` | `{}` | 图标样式 |
| `disabled` | `bool` | `false` | 禁用 |
| `children` | `std::vector<ContextMenuItem>` | 空 | 下拉菜单项 |
| `localizedText` | `std::optional<LocalizedText>` | 空 | 可翻译文字，设置后替换 `text` |

| `ContextMenuItem` 字段 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `text` | `const char *` | `nullptr` | 文字 |
| `shortcut` | `const char *` | `nullptr` | 右侧的快捷键文字；为空时根据 `accelerator` 生成 |
| `iconCodepoint` | `uint32_t` | `0` | 字体图标码点；不为 `0` 时忽略 `iconSrc` |
| `iconSrc` | `const void *` | `nullptr` | 图片，文件路径或 `lv_image_dsc_t*` |
| `iconStyle` | `FontIconStyle` | `{}` | 图标样式 |
| `separator` | `bool` | `false` | 分隔线，其他字段无效 |
| `disabled` | `bool` | `false` | 禁用 |
| `children` | `std::vector<ContextMenuItem>` | 空 | 子菜单 |
| `action` | `std::function<void(MenuContext &)>` | 空 | 点击回调 |
| `accelerator` | `HotkeySpec` | `{}` | 快捷键；`sdlKey` 为 `0` 时没有快捷键 |
| `localizedText` | `std::optional<LocalizedText>` | 空 | 可翻译文字，设置后替换 `text` |

| `MenuBarProps` 字段 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `height` | `int` | `36` | 高度，逻辑像素 |
| `bg` | `uint32_t` | `HIYUI_DEFAULT` | 背景色 |
| `textColor` | `uint32_t` | `HIYUI_DEFAULT` | 文字色 |
| `hoverColor` | `uint32_t` | `HIYUI_DEFAULT` | 悬停颜色 |
| `activeColor` | `uint32_t` | `HIYUI_DEFAULT` | 下拉打开时的颜色 |
| `fontSize` | `int` | `0` | 字号；`0` 使用主题字号 |
| `itemPaddingX` | `int` | `12` | 菜单项左右内边距 |
| `popupMode` | `PopupMode` | `Inline` | 下拉的弹出方式 |

### 各平台表现

| 平台 | 表现 |
| --- | --- |
| Windows、Linux | 菜单栏在标题栏下方；第一次设置菜单时窗口增高一个菜单栏的高度，清除后恢复 |
| macOS | 菜单放到系统顶部菜单栏，窗口内不显示，窗口高度不变 |

macOS 的系统菜单：

- 支持文字、分隔线、禁用、多级子菜单、字体图标和快捷键；不显示 `shortcut` 文字和 `iconSrc` 图片。
- 快捷键中 `primary` 或 `meta` 对应 Command，`ctrl` 对应 Control。`{.sdlKey = 'n', .primary = true}` 显示为 ⌘N。
- 自定义菜单插在系统应用菜单之后、Window 菜单之前。窗口销毁时移除自定义菜单，系统菜单保留。
- 应用名和 Dock 图标读取 Info.plist 的 `CFBundleName`、`CFBundleIconFile`。不是 `.app` 包时使用进程名和系统默认图标。

## 相关页面

- [窗口创建与配置](/window/window-api)
- [常量与哨兵值](/core/constants)
