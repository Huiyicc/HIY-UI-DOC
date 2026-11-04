---
title: 无障碍
---

# 无障碍

让读屏软件能读出组件的名称、类型和状态。大多数组件会自动提供这些信息，只有图标按钮这类没有文字的组件需要补充名称。

```cpp
Button({.iconCodepoint = HIYUI_ICON_SETTINGS})
    .init(bar)
    .accessibilityName(tr("app.settings", "设置"))
    .onClick(openSettings);
```

头文件为 `<hiyui/accessibility/accessibility.h>`，`<hiyui/hiyui.h>` 已包含。

## 平台支持

构建选项 `HIYUI_ENABLE_ACCESSIBILITY` 控制是否编入系统无障碍支持。

| 平台 | 默认值 | 系统服务 |
| --- | --- | --- |
| Windows + SDL | `ON` | UI Automation，可配合讲述人、NVDA |
| macOS + SDL | `ON` | NSAccessibility，可配合 VoiceOver |
| Linux + SDL | `ON` | AT-SPI2，可配合 Orca |
| 其他 | `OFF` | 不支持；设为 `ON` 时 CMake 报错 |

`accessibilitySupported()` 返回当前构建是否编入了无障碍支持。返回 `true` 不代表读屏软件已经打开。不支持的平台上，下面的方法都不起作用。

## 运行时方法表

| 方法 | 返回 | 说明 |
| --- | --- | --- |
| `accessibilityName(text)` | `Widget &` | 设置名称；传入 `tr()` 的结果时随语言切换 |
| `accessibilityDescription(text)` | `Widget &` | 设置补充说明；传入 `tr()` 的结果时随语言切换 |
| `labelledBy(ref)` | `Widget &` | 使用另一个组件的文字作为名称 |
| `accessibility(props)` | `Widget &` | 一次设置多项，见下表 |
| `accessibilityRole(role, group = 0)` | `Widget &` | 修改组件类型；已设置的名称保留 |
| `accessibilityChanged()` | `Widget &` | 内容变化后通知读屏软件重新读取 |

- 组件未初始化时，这些方法不起作用。
- 文字在设置时复制。组件销毁后，相关设置自动解除。

用标签的文字作为输入框的名称：

```cpp
Label label;
label.init(box).text(tr("app.username", "用户名"));
Input input;
input.init(box).labelledBy(label.ref());
```

## AccessibilityProps

| 字段 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `name` | `const char *` | `nullptr` | 名称；`nullptr` 时使用关联标签或组件自身的文字 |
| `description` | `const char *` | `nullptr` | 补充说明；`nullptr` 清除说明 |
| `automationId` | `const char *` | `nullptr` | 自动化测试用的标识，不随语言变化 |
| `decorative` | `bool` | `false` | 设为 `true` 时读屏软件跳过该组件，其中有独立含义的子组件仍会读出 |

## 组件类型

组件初始化时自动设置类型，一般不需要修改。

| `AccessibilityRole` 值 | 自动使用的组件 |
| --- | --- |
| `Window` | 窗口 |
| `Group` | Box、Card、WindowFrame、子菜单等容器 |
| `Text` | Label、Terminal、RichInput |
| `Button` | Button、ToolBar 按钮、TitleBar 窗口按钮 |
| `Checkbox` | Checkbox |
| `Radio` | Radio、Segmented 选项 |
| `Switch` | Switch |
| `Slider` | Slider |
| `Progress` | Progress |
| `Edit` | Input、FloatLabelInput |
| `ComboBox` | Dropdown 及其选项 |
| `Tab` | Tabs、TabsEx 的标签页 |
| `MenuItem` | Menu、MenuBar、ContextMenu 的菜单项 |
| `TreeItem` | Tree 节点 |
| `ListItem` | List 行 |
| `Image` | Image、Icon、Avatar、图表、Spin |
| `Dialog` | MessageBox、ConfirmDialog、PopupPanel |
| `Table` | Table |
| `Cell` | Table 数据行 |

## 读屏软件可以执行的操作

| 组件 | 操作 |
| --- | --- |
| Dropdown、Menu 父项、Tree 节点 | 展开、收起 |
| Tabs、List、Table 行、Tree 节点 | 选中，选中后读出新状态 |
| Table | 读出行数、列数和列标题；按行浏览，每次读出整行文字 |

在 Linux 上，读屏软件读出的组件类型名称跟随 `setLocale()` 设置的语言。

## 相关页面

- [Widget · 提示与无障碍文案](/core/widget#提示与无障碍文案)
- [国际化](/core/i18n)
- [编译参数](/build/options)
