---
title: 桌面滚动
---

# 桌面滚动

桌面端用鼠标滚轮滚动，滚动条浮在内容上，空闲时自动隐藏。

```cpp
VBox list({.scroll = ScrollMode::Vertical});
list.init(parent).height(420);
```

内容超出容器时可以滚动。

| `ScrollMode` 值 | 说明 |
| --- | --- |
| `Off` | 不滚动 |
| `Auto` | 按内容自动选择方向 |
| `Horizontal` | 横向 |
| `Vertical` | 纵向 |
| `Both` | 两个方向 |

VBox、HBox、FlowBox、Input、Table、Tree、Tabs 等组件已内置桌面滚动。容器嵌套时，滚动作用于鼠标下方最内层的可滚动容器。

## 自定义组件

自绘的可滚动组件可以使用 `<hiyui/core/scroll_utils.h>` 中的函数，通常在 `init()` 中调用：

| 函数 | 作用 |
| --- | --- |
| `enablePcScroll(obj)` | 启用滚轮滚动和浮动滚动条 |
| `updatePcScrollDir(obj)` | 修改滚动方向后调用，更新滚动条 |
| `applyScrollbarStyle(obj)` | 只应用浮动滚动条样式，不启用滚轮 |
| `findScrollableAtPoint(parent, p)` | 返回坐标 `p` 处最内层的可滚动对象 |
| `blockPointerDragScroll(obj)` | 禁止拖动内容滚动，仅桌面端有效 |

对象删除时，滚动状态自动释放。

## 相关页面

- [布局 · 滚动](/widgets/layout)
- [自绘组件](/widgets/custom-drawing)
