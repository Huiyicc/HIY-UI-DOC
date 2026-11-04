---
title: 导航组件
---

# 导航组件

| 组件 | 用途 |
| --- | --- |
| [Menu](#menu) | 侧边菜单，支持嵌套和折叠 |
| [MenuBar](#menubar) | 桌面顶部菜单栏 |
| [Tabs](#tabs) | 标签页，带内容面板 |
| [TabsEx](#tabsex) | 会话标签栏，可关闭、重命名、拖拽排序 |
| [Pagination](#pagination) | 页码 |
| [Segmented](#segmented) | 分段单选 |

本页示例中 `parent` 是已挂载的父组件。尺寸单位为逻辑像素，颜色写作 `0xRRGGBB`，`HIYUI_DEFAULT` 表示跟随主题，见 [常量与哨兵值](/core/constants)。

## 共同规则

- 带 `Notify` 参数的方法默认 `Notify::No`，不触发 `onChange()`。传 `Notify::Yes` 时，选中值确实变化才触发。
- 用户点击导致的变化总是触发 `onChange()`。
- 事件方法可多次调用，回调依次追加。传入 `EventHandle *` 可取得解绑句柄。组件销毁时自动解绑。
- `itemText(index, const char *)` 更新文字并解除翻译绑定；`itemText(index, LocalizedText)` 绑定翻译，切换语言时保留选中状态。
- 替换整个列表（`items()`）会清除旧条目的翻译绑定。

## Menu

侧边菜单，支持嵌套、分组和三种宽度模式。

```cpp
#include <hiyui/widget/menu.h>

Menu menu({.width = 200, .height = 360});
menu.init(parent);
menu.items({{.text = "概览"}, {.text = "任务"},
            {.text = "设置", .children = {{.text = "常规"}, {.text = "网络"}}}});
```

### Props 参数表

| 字段 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `width` | `int` | `180` | `Wide` 模式宽度 |
| `height` | `int` | `HIYUI_AUTO` | 高度，自动时按内容 |
| `itemHeight` | `int` | `40` | 每行高度 |
| `selectedIndex` | `int` | `0` | 初始选中的叶节点 |
| `indentPerLevel` | `int` | `16` | 每级子项缩进 |
| `accordion` | `bool` | `true` | 展开一项时收起同级其他项 |
| `iconFillOnSelected` | `bool` | `true` | 选中项的字体图标改为填充样式 |
| `bg` | `uint32_t` | `HIYUI_DEFAULT` | 背景色 |
| `activeColor` | `uint32_t` | `HIYUI_DEFAULT` | 选中项背景色 |
| `activeTextColor` | `uint32_t` | `HIYUI_DEFAULT` | 选中项文字色 |
| `hoverColor` | `uint32_t` | `HIYUI_DEFAULT` | 悬停背景色 |
| `textColor` | `uint32_t` | `HIYUI_DEFAULT` | 未选中项文字色 |
| `fontSize` | `int` | `0` | `0` 使用主题字号 |
| `iconSize` | `int` | `20` | 图标尺寸 |
| `padding` | `int` | `8` | 内边距 |
| `mode` | `MenuMode` | `Wide` | 初始显示模式 |
| `collapsedWidth` | `int` | `56` | `NarrowIcon` 模式宽度 |
| `narrowIconTextWidth` | `int` | `88` | `NarrowIconText` 模式宽度 |
| `showToggleBtn` | `bool` | `true` | 显示模式切换按钮 |
| `toggleBtnPos` | `ToggleBtnPos` | `Bottom` | 切换按钮位置：`Bottom`、`Top`、`None` |
| `toggleIcon` | `uint32_t` | `0` | 当前版本不生效，始终显示默认箭头 |

### MenuItem

| 字段 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `text` | `const char *` | `nullptr` | 文字 |
| `iconSrc` | `const void *` | `nullptr` | 图片图标 |
| `iconCodepoint` | `uint32_t` | `0` | 字体图标；非零时替代 `iconSrc` |
| `iconStyle` | `FontIconStyle` | `{}` | 字体图标样式 |
| `separator` | `bool` | `false` | 作为分隔线 |
| `groupTag` | `const char *` | `nullptr` | 分隔线上方的分组标题，仅分隔线有效 |
| `expanded` | `bool` | `false` | 父项初始展开 |
| `data` | `int` | `0` | 应用数据 |
| `children` | `std::vector<MenuItem>` | `{}` | 子项；非空时为可展开的父项 |

| `MenuMode` 值 | 说明 |
| --- | --- |
| `Wide` | 图标在左、文字在右，子项在菜单内展开 |
| `NarrowIcon` | 只显示图标，悬停父项弹出子菜单 |
| `NarrowIconText` | 图标在上、文字在下，悬停父项弹出子菜单 |

### 两种索引

| 索引 | 计数范围 | 使用的方法 |
| --- | --- | --- |
| 叶索引 | 只数可选择的叶节点 | `selectedIndex()`、`itemData()`、`onChange()` |
| 节点索引 | 按先序遍历数所有项，含父项和分隔线 | `expandItem()`、`itemText()`、`onExpand()` |

上例中“设置”的节点索引是 `2`；“常规”的叶索引是 `2`，节点索引是 `3`。

### 运行时方法表

| 方法 | 返回 | 说明 |
| --- | --- | --- |
| `items(list, notify)` | `Menu &` | 替换整个菜单；原叶索引仍有效时保留选中，否则无选中 |
| `selectedIndex(leaf, notify)` | `Menu &` | 选中叶节点；`HIYUI_NO_SELECTION` 清除选中，越界无操作 |
| `selectedIndex()` | `int` | 当前叶索引；无选中返回 `HIYUI_NO_SELECTION` |
| `itemData(leaf)` | `int` | 叶节点的 `data`；越界返回 `0` |
| `expandItem(node, expanded = true)` | `Menu &` | 展开或收起父项 |
| `collapseAll()` | `Menu &` | 收起所有父项 |
| `mode(MenuMode)` / `mode()` | `Menu &` / `MenuMode` | 设置或读取显示模式 |
| `collapsed(bool)` | `Menu &` | `true` 切到 `NarrowIcon`，`false` 切到 `Wide` |
| `isCollapsed()` | `bool` | 两种窄模式都返回 `true` |
| `itemText(node, text)` | `Menu &` | 更新文字；越界无操作，`nullptr` 显示空文字 |
| `onChange(f)` | `Menu &` | `f(int leaf)`，选中项变化时 |
| `onActivate(f)` | `Menu &` | 点击叶节点时，重复点击当前项也触发 |
| `onExpand(f)` | `Menu &` | `f(int node, bool expanded)` |
| `onCollapse(f)` | `Menu &` | 显示模式切换时，参数为是否处于窄模式 |

`items()` 调用后，旧菜单行的 `Ref` 立即失效。

## MenuBar

桌面顶部菜单栏。只在 SDL 桌面构建中可用。

```cpp
#include <hiyui/widget/menu_bar.h>

MenuBar bar;
bar.init(parent);
bar.items({{.text = "文件", .children = {{.text = "打开"}, {.text = "保存"}}}});
```

### Props 参数表

| 字段 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `height` | `int` | `36` | 高度 |
| `bg` | `uint32_t` | `HIYUI_DEFAULT` | 背景色 |
| `textColor` | `uint32_t` | `HIYUI_DEFAULT` | 文字色 |
| `hoverColor` | `uint32_t` | `HIYUI_DEFAULT` | 顶层项悬停色 |
| `activeColor` | `uint32_t` | `HIYUI_DEFAULT` | 下拉打开时顶层项背景色 |
| `fontSize` | `int` | `0` | `0` 使用主题字号 |
| `itemPaddingX` | `int` | `12` | 顶层项水平内边距 |
| `popupMode` | `PopupMode` | `Inline` | `Inline` 在窗口内弹出；`Window` 用独立系统窗口弹出，无法创建时退回 `Inline` |

### MenuBarItem

| 字段 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `text` | `const char *` | `nullptr` | 顶层项文字 |
| `iconCodepoint` | `uint32_t` | `0` | 字体图标；`0` 不显示 |
| `iconStyle` | `FontIconStyle` | `{}` | 字体图标样式 |
| `disabled` | `bool` | `false` | 禁用后点击不弹出 |
| `children` | `std::vector<ContextMenuItem>` | `{}` | 下拉菜单项 |
| `localizedText` | `std::optional<LocalizedText>` | `{}` | 设置后替代 `text`，随语言切换 |

### 运行时方法表

| 方法 | 返回 | 说明 |
| --- | --- | --- |
| `items(list)` | `MenuBar &` | 替换全部菜单；空列表清空 |
| `palette(MenuBarPalette)` | `MenuBar &` | 修改配色，保留菜单和快捷键；可在挂载前调用 |

`MenuBarPalette` 的字段为 `bg`、`textColor`、`hoverColor`、`activeColor`、`activeTextColor`、`disabledTextColor`，默认均为 `HIYUI_DEFAULT`。

下拉项通过 `ContextMenuItem::action` 响应点击，通过 `accelerator` 注册快捷键。替换菜单或销毁菜单栏时，旧快捷键自动注销。

## Tabs

标签栏加内容面板，标签栏可放在四个方向。

```cpp
#include <hiyui/widget/tabs.h>

Tabs tabs({.width = 600, .height = 360});
tabs.init(parent);
tabs.items({{.text = "常规"}, {.text = "网络"}});
tabs.tabPanel(0, [](Widget &panel) {
  Label({.text = "常规设置"}).init(panel);
});
```

### Props 参数表

| 字段 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `activeIndex` | `int` | `0` | 初始激活的标签 |
| `position` | `TabPosition` | `Top` | 标签栏位置：`Top`、`Bottom`、`Left`、`Right` |
| `tabBarHeight` | `int` | `44` | 标签栏高度；在左右两侧时为宽度 |
| `width` | `int` | `HIYUI_AUTO` | 自动时填满父容器 |
| `height` | `int` | `HIYUI_AUTO` | 自动时按内容 |
| `activeColor` | `uint32_t` | `HIYUI_DEFAULT` | 激活标签颜色，默认主题 `Primary` |
| `inactiveColor` | `uint32_t` | `HIYUI_DEFAULT` | 未激活标签颜色，默认主题 `TextSecondary` |
| `bg` | `uint32_t` | `HIYUI_DEFAULT` | 背景色 |
| `fontSize` | `int` | `0` | `0` 使用主题字号 |
| `maxVisibleTabs` | `int` | `0` | `0` 按宽度判断是否溢出；正数表示超过该数量就显示滚动入口 |

### TabItem

| 字段 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `text` | `const char *` | `nullptr` | 文字，设置时复制 |
| `iconCodepoint` | `uint32_t` | `0` | 字体图标 |
| `iconSrc` | `const void *` | `nullptr` | 图片图标 |
| `iconStyle` | `FontIconStyle` | `{}` | 字体图标样式 |
| `data` | `int` | `0` | 应用数据 |

### 运行时方法表

| 方法 | 返回 | 说明 |
| --- | --- | --- |
| `items(list, notify)` | `Tabs &` | 替换全部标签，旧面板和其中内容一起销毁 |
| `appendItems(list, notify)` | `Tabs &` | 追加标签，保留现有面板 |
| `activeIndex(i, notify)` | `Tabs &` | 切换标签；越界无操作 |
| `activeIndex()` | `int` | 当前索引；没有标签时返回 `HIYUI_NO_SELECTION` |
| `position(TabPosition)` | `Tabs &` | 运行时改变标签栏位置 |
| `tabPanel(i, builder)` | `Tabs &` | 用 `builder(Widget &panel)` 填充第 `i` 页；越界不执行 |
| `itemData(i)` | `int` | 应用数据；越界返回 `0` |
| `itemText(i, text)` | `Tabs &` | 更新标签文字 |
| `activeColor(ThemeRole)`、`inactiveColor(ThemeRole)` | `Tabs &` | 颜色绑定到主题角色 |
| `onChange(f)` | `Tabs &` | `f(int index)` |

滑动内容页时，激活标签和指示条同步更新。

## TabsEx

会话标签栏，用于终端、远程连接等多会话场景。内容区由应用自己管理。

```cpp
#include <hiyui/widget/tabs_ex.h>

TabsEx tabs;
tabs.init(parent);
tabs.items({{.title = "本地", .host = "127.0.0.1"}, {.host = "192.168.1.10"}});
tabs.connectionState(0, TabConnectionState::Connected);
```

### Props 参数表

| 字段 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `activeIndex` | `int` | `0` | 初始激活的标签 |
| `width` | `int` | `HIYUI_AUTO` | 自动时填满父容器 |
| `height` | `int` | `36` | 高度 |
| `fontSize` | `int` | `0` | `0` 使用主题字号 |
| `bg` | `uint32_t` | `HIYUI_DEFAULT` | 背景色 |
| `activeBg` | `uint32_t` | `HIYUI_DEFAULT` | 激活标签背景色 |
| `indicatorColor` | `uint32_t` | `HIYUI_DEFAULT` | 指示条颜色，默认主题 `Primary` |
| `indicatorSide` | `TabIndicatorSide` | `Bottom` | 指示条位置：`Bottom`、`Top` |
| `animated` | `bool` | `true` | 指示条和滚动动画；主题关闭动画时也关闭 |

### TabsExItem

| 字段 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `title` | `const char *` | `nullptr` | 标题；为空时显示 `host` |
| `host` | `const char *` | `nullptr` | 主机名或 IP |
| `iconCodepoint` | `uint32_t` | `0` | 字体图标；非零时替代 `iconSrc` |
| `iconSrc` | `const void *` | `nullptr` | 图片图标；路径会复制，图片描述符须在该项存在期间保持有效 |
| `iconStyle` | `FontIconStyle` | `{}` | 字体图标样式 |
| `connection` | `TabConnectionState` | `Disconnected` | `Connected`、`Disconnected`、`Error`、`Connecting` |
| `showStatus` | `bool` | `true` | 显示状态圆点 |
| `closable` | `bool` | `true` | 可关闭；关闭按钮在悬停或激活时显示 |
| `pinned` | `bool` | `false` | 固定到左侧分组 |
| `disabled` | `bool` | `false` | 不能激活和拖动 |
| `data` | `int` | `0` | 应用数据 |

### 运行时方法表

| 方法 | 返回 | 说明 |
| --- | --- | --- |
| `items(list, notify)` | `TabsEx &` | 替换全部标签；也可传标题列表 `{"a", "b"}` |
| `append(item, notify)` | `TabsEx &` | 追加到所属分组末尾 |
| `removeTab(i, notify)` | `TabsEx &` | 删除标签；越界无操作 |
| `activeIndex(i, notify)` / `activeIndex()` | `TabsEx &` / `int` | 设置或读取激活项；禁用项和越界无操作；无可选项返回 `HIYUI_NO_SELECTION` |
| `scrollToTab(i)` | `TabsEx &` | 滚动到标签 |
| `itemCount()` | `int` | 标签数量 |
| `itemData(i)` | `int` | 应用数据；越界返回 `0` |
| `tabTitle(i)` | `std::string` | 当前显示的标题；越界返回空字符串 |
| `connectionState(i, state)` | `TabsEx &` | 更新连接状态 |
| `closable(i, bool)` | `TabsEx &` | 设置是否可关闭 |
| `pinned(i, bool = true, notify)` / `isPinned(i)` | `TabsEx &` / `bool` | 设置或查询固定状态 |
| `rename(i, title)` | `TabsEx &` | 修改标题；`nullptr` 或空字符串恢复显示 `host` |

### 事件

| 方法 | 触发时机 |
| --- | --- |
| `onChange(f)` | 激活项变化 |
| `onCloseRequest(f)` | 点击关闭按钮。组件不会自己删除标签，应用清理会话后调用 `removeTab()` |
| `onNewRequest(f)` | 点击新建按钮，`index` 为 `HIYUI_NO_SELECTION` |
| `onRightClick(f)` | 右键点击标签 |
| `onRename(f)` | 双击标题编辑后按 Enter 提交；Esc 或失去焦点取消 |
| `onReorder(f)` | 拖动排序完成 |

回调可以不带参数、接收 `int index`，或接收 `const TabsExEvent &`：

| 字段 | 说明 |
| --- | --- |
| `type` | 事件类型 |
| `index` | 当前标签索引 |
| `previousIndex` | 激活变化前或拖动开始时的索引 |
| `data` | 该标签的 `data` |
| `text` | 当前标题，只在回调中有效，需要保存时复制 |
| `pinned` | 是否固定 |

固定的标签排在普通标签前，拖动只能在同一分组内移动。固定、删除、排序都会改变索引，用 `data` 关联会话更可靠。

## Pagination

页码导航，页码从 `1` 开始。宽度不足时自动减少显示的页码。

```cpp
#include <hiyui/widget/pagination.h>

Pagination pagination({.total = 500, .pageSize = 10});
pagination.init(parent).fillWidth();
```

### Props 参数表

| 字段 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `total` | `int` | `0` | 总条数 |
| `current` | `int` | `1` | 初始页码 |
| `pageSize` | `int` | `10` | 每页条数 |
| `width` | `int` | `HIYUI_AUTO` | 自动时按内容 |
| `activeColor` | `uint32_t` | `HIYUI_DEFAULT` | 当前页颜色，默认主题 `Primary` |
| `textColor` | `uint32_t` | `HIYUI_DEFAULT` | 页码文字色 |
| `fontSize` | `int` | `0` | `0` 使用主题字号 |
| `buttonSize` | `int` | `32` | 页码按钮尺寸 |

### 运行时方法表

| 方法 | 返回 | 说明 |
| --- | --- | --- |
| `currentPage(page, notify)` | `Pagination &` | 跳转；越界无操作 |
| `currentPage()` | `int` | 当前页码 |
| `totalPages()` | `int` | 总页数，至少为 `1` |
| `activeColor(ThemeRole)`、`textColor(ThemeRole)` | `Pagination &` | 颜色绑定到主题角色 |
| `onChange(f)` | `Pagination &` | `f(int page)` |

`total` 或 `pageSize` 不大于 `0` 时显示一页。最多显示 5 个页码，当前页居中。

## Segmented

分段单选，选中项下方有滑块。

```cpp
#include <hiyui/widget/segmented.h>

Segmented segmented({.selectedIndex = 1});
segmented.init(parent);
segmented.items({"日", "周", "月"});
```

### Props 参数表

| 字段 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `selectedIndex` | `int` | `0` | 初始选中项 |
| `size` | `SegmentedSize` | `Medium` | 尺寸预设 |
| `display` | `SegmentedDisplay` | `IconAndText` | `IconAndText` 显示文字和图标；`IconOnly` 显示方形图标格，没有图标的项显示文字 |
| `width` | `int` | `HIYUI_AUTO` | 自动时填满父容器 |
| `height` | `int` | `HIYUI_AUTO` | 自动时由 `size` 决定 |
| `activeColor` | `uint32_t` | `HIYUI_DEFAULT` | 选中项文字色 |
| `activeBg` | `uint32_t` | `HIYUI_DEFAULT` | 滑块颜色 |
| `bg` | `uint32_t` | `HIYUI_DEFAULT` | 背景色 |
| `textColor` | `uint32_t` | `HIYUI_DEFAULT` | 未选中项文字色 |
| `fontSize` | `int` | `0` | `0` 由 `size` 决定 |
| `radius` | `int` | `HIYUI_NONE_INT` | 未设置时由 `size` 决定 |
| `animated` | `bool` | `true` | 滑块动画；主题关闭动画时也关闭 |

| `SegmentedSize` 值 | 高度 | 字号 | 圆角 |
| --- | --- | --- | --- |
| `Small` | `26` | `12` | `4` |
| `Medium` | `32` | `14` | `6` |
| `Large` | `40` | `16` | `8` |
| `Fit` | 使用 `height`；未设置时为 `32` | — | — |

### SegmentedItem

| 字段 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `text` | `const char *` | `nullptr` | 文字 |
| `tooltip` | `const char *` | `nullptr` | 悬停提示 |
| `iconCodepoint` | `uint32_t` | `0` | 字体图标 |
| `selectedIconCodepoint` | `uint32_t` | `0` | 选中时的图标，切换时图标形状过渡；`0` 使用 `iconCodepoint` |
| `iconSrc` | `const void *` | `nullptr` | 图片图标 |
| `iconStyle` | `FontIconStyle` | `{}` | 字体图标样式 |
| `disabled` | `bool` | `false` | 禁用 |
| `data` | `int` | `0` | 应用数据 |

### 运行时方法表

| 方法 | 返回 | 说明 |
| --- | --- | --- |
| `items(list, notify)` | `Segmented &` | 替换选项，也可传文字列表；原选中项仍可选时保留 |
| `selectedIndex(i, notify)` | `Segmented &` | 选中；越界或禁用项无操作 |
| `selectedIndex()` | `int` | 当前选中；无可选项返回 `HIYUI_NO_SELECTION` |
| `itemData(i)` | `int` | 应用数据；越界返回 `0` |
| `itemText(i, text)` | `Segmented &` | 更新文字，不触发 `onChange()` |
| `disableItem(i, disable = true, notify)` | `Segmented &` | 禁用或启用单项 |
| `activeColor(ThemeRole)`、`activeBg(ThemeRole)`、`textColor(ThemeRole)` | `Segmented &` | 颜色绑定到主题角色 |
| `onChange(f)` | `Segmented &` | `f(int index)` |

禁用当前选中项时，选中左侧第一个可用项，左侧没有则选右侧。全部禁用后无选中项；之后启用某项时选中该项。

## 相关页面

- [事件](/core/event-system)
- [国际化](/core/i18n)
- [主题](/styling/theme)
