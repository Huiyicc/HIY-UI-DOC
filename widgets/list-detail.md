---
title: 列表详情
---

# 列表详情

`ListDetail` 在宽屏并排显示列表和详情，在窄屏一次只显示其中一个。切换时组件不重建，输入内容和滚动位置都保留。

```cpp
#include <hiyui/widget/list_detail.h>

auto page = ListDetail{}(
  ListDetailList{}(Label{.text = "设备列表"}),
  ListDetailContent{}(Label{.text = "设备详情"})
);
page.init(parent);
```

`parent` 需要有确定的尺寸。`ListDetail` 默认填满父容器。

## Props 参数表

| 字段 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `splitMinWidth` | `int` | `720` | 宽度达到此值时并排显示；必须大于 `listWidth + gap` |
| `listWidth` | `int` | `240` | 并排时列表的宽度，必须为正 |
| `gap` | `int` | `12` | 并排时两栏间距，不能为负 |
| `animated` | `bool` | `true` | 窄屏切换时使用动画；主题关闭动画时直接切换 |

宽度按 `ListDetail` 自身内容区计算，单位是逻辑像素。Props 无效时不创建组件。

## 运行时方法表

| 方法 | 返回 | 说明 |
| --- | --- | --- |
| `activePane(pane, notify = Notify::No)` | `ListDetail &` | 切换到列表或详情；没有详情区时切到 `Detail` 无操作；可在挂载前调用 |
| `activePane()` | `ListDetailPane` | 当前区域；未挂载时为 `List` |
| `presentation()` | `ListDetailPresentation` | 当前是单栏还是并排；未挂载时为 `Single` |
| `back()` | `bool` | 窄屏显示详情时切回列表并返回 `true`；其他情况返回 `false` |
| `onChange(f, handle = nullptr)` | `ListDetail &` | 区域变化时调用，`f` 可接收 `ListDetailPane`、`Event &` 或无参数 |

| `ListDetailPane` 值 | 说明 |
| --- | --- |
| `List` | 列表区 |
| `Detail` | 详情区 |

| `ListDetailPresentation` 值 | 说明 |
| --- | --- |
| `Single` | 宽度不足，只显示当前区域 |
| `Split` | 并排显示，列表宽 `listWidth`，详情占剩余宽度 |

- `onChange()` 只在区域切换时触发。宽度变化导致的单栏/并排切换不触发。
- `Notify::Yes` 只在区域确实变化时触发。
- `back()` 只切换区域，不处理页面历史，也不保存或丢弃草稿。

## 区域

| 组件 | 说明 |
| --- | --- |
| `ListDetailList` | 列表区，没有 Props |
| `ListDetailContent` | 详情区，没有 Props |

- 两者都必须是 `ListDetail` 的直接子组件，每种最多一个。父组件不是 `ListDetail` 或已经存在同类区域时，`init()` 不创建组件。
- 只有一个区域时，该区域填满容器。
- 删除详情区后自动回到 `List`。删除列表区后详情区保留。
- 进入某个区域时，焦点恢复到该区域上次聚焦的组件。

## 示例

每个区域放一个可滚动的 `VBox`，按钮切换区域：

```cpp
ListDetail page({.splitMinWidth = 560, .listWidth = 224, .gap = 16});
const auto panes = page.ref();
page(
  ListDetailList{}(
    VBox{.gap = 8, .scroll = ScrollMode::Vertical}(
      Button{.text = "查看设备"}.onClick([panes] {
        if (panes) panes->activePane(ListDetailPane::Detail);
      })
    ).fill()
  ),
  ListDetailContent{}(
    VBox{.gap = 8, .scroll = ScrollMode::Vertical}(
      Label{.text = "设备详情"},
      Button{.text = "返回列表"}.onClick([panes] {
        if (panes) panes->back();
      })
    ).fill()
  )
);
page.init(parent);
```

回调按值保存 `panes`，局部变量离开作用域后回调仍然可用。

窗口级的返回按钮调用 `Window::requestBack()`，它会先关闭弹层，再交给当前的 `ListDetail` 执行 `back()`，见 [返回请求](/window/multi-window#返回请求)。

## 相关页面

- [布局](/widgets/layout)
- [响应式布局](/core/responsive)
- [跨端任务与布局](/guide/cross-platform)
