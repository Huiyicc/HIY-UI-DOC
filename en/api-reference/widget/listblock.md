---
title: "ListBlock"
---

# ListBlock <Badge type="info" text="Class" />

**Header:** `#include <hiyui/widget/list_block.h>`

**Namespace:** `hiyui`

普通流文档列表，直接 `ListBlockItem` 子项共享编号规则，所有操作在 UI 线程调用。 按进入父级的顺序编号，Flex order 不改变编号；隐藏条目不计数，嵌套列表独立计数。 非条目子组件正常布局但不参与编号。 非法属性不创建组件；组件及条目默认使用块外边距折叠。

**Inherits:** `hiyui::Container< ListBlock >`

## Public Methods

### options

```cpp
ListBlock & options(const ListBlockProps &value) &
```

替换编号和默认标记规则，支持挂载前调用；不重置已挂载组件的内边距，非法值或销毁后无操作。
