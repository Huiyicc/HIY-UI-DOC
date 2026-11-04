---
title: 文档列表
---

## ListBlock

`ListBlock` 组织普通流列表，直接 `ListBlockItem` 子项共享编号规则。所有操作在 UI 线程调用；HTML 与 XML 均关闭时也可使用。

### 头文件

组件及条目声明位于同一个头文件。

```cpp
#include <hiyui/widget/list_block.h>
#include <hiyui/widget/label.h>
using namespace hiyui;
```

### 最小示例

`parent` 为已挂载父组件。以下列表从 12 开始编号。

```cpp
ListBlock list({.marker = ListMarker::Decimal, .start = 12});
list.init(parent);
list(ListBlockItem{}(Label({.text = "记录光线"})),
     ListBlockItem{}(Label({.text = "整理笔记"})));
```

### Props 参数表

| 字段 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| marker | ListMarker | Disc | 默认标记；Inherit 使用 Disc |
| start | int | 1 | 起始编号 |
| reversed | bool | false | 后续条目递减编号 |
| startFromCount | bool | false | 使用当前可见直接条目数作为起始编号，覆盖 start |
| indent | int | 40 | 初始左内边距，0–1000000 逻辑像素；可由 boxLayout padding 覆盖 |

### 运行时方法表

| 方法 | 返回 | 说明 |
| --- | --- | --- |
| options(const ListBlockProps&) | ListBlock& / ListBlock&& | 替换编号与默认标记；支持挂载前设置，不重置已挂载列表内边距；非法值或销毁后无操作 |

### 标记

| 值 | 说明 |
| --- | --- |
| Inherit | 列表使用 Disc；条目使用直接父列表的标记，无父列表时使用 Disc |
| Disc | 实心圆 |
| Circle | 空心圆 |
| Square | 实心方块 |
| Decimal | 十进制编号 |
| None | 隐藏标记，条目仍参与编号 |

### 进阶用法

按进入父级的顺序编号，Flex order 不改变编号。隐藏或 `listed=false` 的条目不计数；嵌套列表独立计数。其他直接子组件参与布局，但不参与编号。

列表及条目默认启用块外边距折叠。标记位于左侧盒外；列表左内边距为标记留出空间。主题和 DPI 更新会更新字体、标记位置与尺寸。

## ListBlockItem

`ListBlockItem` 接受普通子组件作为内容，外侧标记与第一个可见文字行对齐。可组合 `Label`、`RichText`、容器和嵌套列表。

### 头文件

使用列表组件头文件。

```cpp
#include <hiyui/widget/list_block.h>
```

### 最小示例

`list` 为已挂载的 `ListBlock`。本条及后续条目从 20 重新编号。

```cpp
ListBlockItem item({.value = 20, .hasValue = true});
item.init(list);
item(Label({.text = "从这里继续记录"}));
```

### Props 参数表

| 字段 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| marker | ListMarker | Inherit | 使用直接父列表标记；无父列表时使用 Disc |
| value | int | 0 | hasValue 为 true 时采用的编号 |
| hasValue | bool | false | 从 value 重新编号，后续条目继续递增或递减 |
| listed | bool | true | false 时不显示标记且不参与编号 |

### 运行时方法表

| 方法 | 返回 | 说明 |
| --- | --- | --- |
| options(const ListBlockItemProps&) | ListBlockItem& / ListBlockItem&& | 替换条目设置，支持挂载前调用；非法值或销毁后无操作 |
| ordinal() const | int64_t | 当前编号；未挂载、隐藏、listed=false 或销毁后为 0；无父列表时从 1 或 value 开始 |
| marker() const | ListMarker | 当前有效标记；未挂载、隐藏、listed=false 或销毁后为 None |

### 进阶用法

标记使用条目的字体与文字颜色，标记和内容的间隙为字体行高的一半。无文字时按条目字体定位；无可见流内子组件时保留一行高度，`None` 或 `listed=false` 时不保留。

文档列表没有选择状态、固定项高和虚拟滚动语义。

## 相关页面

- [HTML 布局](/core/html-layout)
- [RichText](/widgets/rich-text)
- [Container 与 Ref](/core/container-ref)
