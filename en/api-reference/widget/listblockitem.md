---
title: "ListBlockItem"
---

# ListBlockItem <Badge type="info" text="Class" />

**Header:** `#include <hiyui/widget/list_block.h>`

**Namespace:** `hiyui`

文档列表条目，子组件按块流排列，外侧标记与首个可见文字行的基线对齐。 无文字时按本组件字体定位标记；无可见流内子组件时保留一行高度，None 或 listed=false 时不保留。 标记使用本组件字体及文字颜色，位于左侧盒外，间隙为本字体行高的一半。

**Inherits:** `hiyui::Container< ListBlockItem >`

## Public Methods

### options

```cpp
ListBlockItem & options(const ListBlockItemProps &value) &
```

替换条目标记和编号覆盖，支持挂载前调用；非法值或销毁后无操作。

### ordinal

```cpp
int64_t ordinal() const
```

当前编号；未挂载、隐藏、listed=false 或销毁后返回 0，无父列表时从 1 或 value 开始。

### marker

```cpp
ListMarker marker() const
```

当前有效标记；未挂载、隐藏、listed=false 或销毁后为 None。
