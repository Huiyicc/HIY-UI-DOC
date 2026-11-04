---
title: 复合组件
---

# 复合组件

带弹层、内部结构或大量数据的组件。每个组件的完整字段见 [API 参考](/api-reference/)。

## 组件一览

| 类别 | 组件 |
| --- | --- |
| 容器 | `Card`、`Carousel`、`TitleBar` |
| 导航 | [Tabs](/widgets/navigation#tabs)、[TabsEx](/widgets/navigation#tabsex)、[Menu](/widgets/navigation#menu)、[MenuBar](/widgets/navigation#menubar)、[Segmented](/widgets/navigation#segmented)、[Pagination](/widgets/navigation#pagination) |
| 选择器 | `Dropdown`、`DatePicker`、`TimePicker`、`ColorPicker` |
| 弹层 | `ContextMenu`、`PopupPanel` |
| 数据 | `List`、`TemplateList<T>`、`Table`、`Tree`、`ChatList` |
| 对话框 | `ConfirmDialog`、`MessageBox`、`Toast` |
| 图表 | `LineChart`、`BarChart`、`PieChart`、`GaugeChart`、`WaveformChart` |

## 下拉框

```cpp
Dropdown dropdown({.selectedIndex = 1});
dropdown.init(parent);
dropdown.items({{"Small"}, {"Medium"}, {"Large"}});
dropdown.onChange([&] { setSize(dropdown.selectedIndex()); });
```

## 日期、时间与颜色选择器

`presentation` 决定面板的显示方式：

```cpp
DatePicker picker({
  .placement = DatePickerPlacement::BottomRight,
  .presentation = PickerPresentation::Auto,
});
picker.init(parent);
```

| `PickerPresentation` 值 | 说明 |
| --- | --- |
| `Auto` | 打开时窗口可用宽度小于 720 用底部面板，否则用弹出面板 |
| `Anchored` | 在输入框旁弹出，方向由 `placement` 决定 |
| `BottomSheet` | 在窗口底部显示全宽面板，忽略 `placement` |

可用宽度取 [`WindowArea.availableArea`](/core/responsive#窗口区域)，已扣除安全区和键盘遮挡。

| 情况 | 行为 |
| --- | --- |
| 打开期间窗口尺寸变化 | 按当前方式重新布局，放不下时内容可滚动 |
| 可用区域为空，或输入框销毁、隐藏、移到其他窗口 | 关闭面板 |
| 返回请求 | 关闭面板，不再传给后方页面 |
| 切换主题 | 关闭日期、时间面板；颜色面板未设置 `palette()` 时关闭，设置过时保留并更新颜色 |
| DPI 变化 | 关闭日期、时间面板；颜色面板重新布局 |

`ColorPickerProps::panelMode` 为 `true` 时，颜色面板直接嵌在父容器中，忽略 `presentation`。

### ColorPicker 配色

`palette()` 只修改当前选择器的颜色，不影响全局主题：

```cpp
ColorPicker picker({.color = 0x2196F3});
picker.init(parent).palette({
  .bg = 0x252526, .inputBg = 0x1e1e1e, .textColor = 0xcccccc,
  .secondaryTextColor = 0x9d9d9d, .borderColor = 0x3f3f46, .accentColor = 0x0078d4,
});
```

| `ColorPickerPalette` 字段 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `bg` | `uint32_t` | `HIYUI_DEFAULT` | 面板背景 |
| `inputBg` | `uint32_t` | `HIYUI_DEFAULT` | 输入框和未选中模式按钮背景 |
| `textColor` | `uint32_t` | `HIYUI_DEFAULT` | 输入文字 |
| `secondaryTextColor` | `uint32_t` | `HIYUI_DEFAULT` | 标签和未选中模式文字 |
| `borderColor` | `uint32_t` | `HIYUI_DEFAULT` | 面板、色块、输入框边框 |
| `accentColor` | `uint32_t` | `HIYUI_DEFAULT` | 聚焦边框和选中模式按钮 |

`HIYUI_DEFAULT` 表示跟随主题，见 [常量与哨兵值](/core/constants)。

- 可以在挂载前调用，组件销毁后调用无效果。
- 不会改变已选颜色、正在编辑的值、输入模式和面板的开关状态，已打开的面板立即更新。
- `palette({})` 恢复全部跟随主题。

## 弹层

`Dropdown`、各选择器、`ContextMenu`、`PopupPanel` 都显示在独立弹层中。父组件、滚动容器或窗口关闭时，弹层一起关闭。

### PopupPanel

| `PopupMode` 值 | 说明 |
| --- | --- |
| `Inline` | 默认值，在窗口内弹出 |
| `Window` | 在独立的系统子窗口中弹出，仅桌面 SDL；没有窗口管理器或 `closeOnOutsideClick` 为 `false` 时改用 `Inline` |

面板关闭时，构造回调中创建的子组件一起销毁。

### ContextMenu

```cpp
ContextMenu::open(items, x, y, screen, owner, mode, maxHeight, closed);
ContextMenu::close(screen);
```

| 参数 | 说明 |
| --- | --- |
| `items` | 菜单项，调用时复制 |
| `x`、`y` | 屏幕上的物理像素坐标 |
| `screen` | 菜单所在屏幕 |
| `owner` | 所属组件，可以为空 |
| `closed` | 菜单关闭时调用一次，可在其中再次打开菜单；打开失败时不调用 |

`open()` 返回是否打开成功。`close()` 重复调用无效果。

菜单项的 `localizedText` 可以设置为 `tr()` 或 `trn()` 的返回值，设置后替代 `text`。复制、粘贴等内置菜单项的文字自动翻译。

## 数据组件

| 组件 | 数据 |
| --- | --- |
| `List` | `ListItem` 数组 |
| `TemplateList<T>` | 数据数组和 `ItemTemplate<T>` |
| `Table` | `TableColumn`、`TableRow` |
| `Tree` | `TreeNodeConfig` |
| `ChatList` | `ChatItem` |

`TemplateList`、`Table`、`Tree` 只为可见的行创建组件，数据量大时也能流畅滚动。修改数据后调用组件的刷新或批量更新方法。

## 对话框与通知

```cpp
Toast::success(tr("app.saved", "已保存"));
```

`Toast::info()`、`success()`、`warning()`、`error()` 默认显示 3000 毫秒，`duration` 为 `0` 时不自动关闭。默认位置为 `ToastPosition::TopCenter`。

`ConfirmDialogProps::confirmText`、`cancelText` 和 `MessageBoxProps::confirmText` 默认为 `nullptr`，使用库内按钮文字，并随语言切换。

不要在回调中保存对话框内部对象的指针。

## 多语言文字

以下方法接受 `LocalizedText`，切换语言时自动更新文字。每个方法都有 `const char *` 重载，调用后取消翻译、固定为该文字。

| 方法 | 返回 | 说明 |
| --- | --- | --- |
| `Card::title(text)` | `Card &` | 卡片标题；没有标题区域时自动创建 |
| `TitleBar::title(text)` | `TitleBar &` | 标题栏文字 |
| `Tabs::itemText(index, text)` | `Tabs &` | 第 `index` 个标签，从 `0` 开始 |
| `Menu::itemText(index, text)` | `Menu &` | 按前序遍历计数，包含父项和分隔线 |
| `Segmented::itemText(index, text)` | `Segmented &` | 第 `index` 段，从 `0` 开始 |
| `Dropdown::itemText(index, text)` | `Dropdown &` | 第 `index` 项，从 `0` 开始 |
| `Dropdown::placeholder(text)` | `Dropdown &` | 占位文字；`nullptr` 恢复默认 |
| `DatePicker::placeholder(text)` | `DatePicker &` | 占位文字；`nullptr` 恢复默认 |
| `TimePicker::placeholder(text)` | `TimePicker &` | 占位文字；`nullptr` 恢复默认 |
| `ConfirmDialog::title()`、`content()`、`confirmText()`、`cancelText()` | `ConfirmDialog &` | 标题、正文、按钮 |
| `MessageBox::title()`、`content()`、`confirmText()` | `MessageBox &` | 标题、正文、按钮 |
| `Toast::message(text)` | `Toast &` | 通知文字 |

```cpp
tabs.itemText(0, tr("settings.general", "常规"))
    .itemText(1, tr("settings.advanced", "高级"));
```

- 索引越界时不做任何操作。
- 切换语言时保留选中项、内容面板和已选值。
- 用 `items()` 替换整组条目时，条目上的翻译绑定一并清除。
- `Menu` 的分隔线只更新已有的分组标题。
- 对话框显示后只能更新已创建的文字区域。需要在显示后绑定标题或正文时，创建时传入非空字符串（可以是 `""`）。
- 选择器的日期标题、星期名、确认按钮，以及下拉框的搜索提示和无结果提示，都自动翻译。

语言包见 [国际化](/core/i18n)。

## 分页宽度

`PaginationProps::width` 默认为 `HIYUI_AUTO`，按内容宽度显示全部页码。设置宽度或调用 `fillWidth()` 后，页码数量随容器宽度增减，当前页不变。

```cpp
Pagination pagination({.total = 500, .pageSize = 10, .buttonSize = 32});
pagination.init(parent).fillWidth();
pagination.onChange([](int page) { loadPage(page); });
```

## 图表

图表共用坐标轴、图例和交互配置。大量时序数据使用 `TiledPointBuffer`。

## 相关页面

- [导航组件](/widgets/navigation)
- [国际化](/core/i18n)
- [响应式布局](/core/responsive)
