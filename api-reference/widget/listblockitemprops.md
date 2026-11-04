---
title: "ListBlockItemProps"
---

# ListBlockItemProps <Badge type="info" text="结构体" />

**头文件：** `#include <hiyui/widget/list_block.h>`

**命名空间：** `hiyui`

## 公开成员

### marker

```cpp
ListMarker marker
```

使用直接父列表的标记；没有父列表时为 Disc。

### hasValue

```cpp
bool hasValue
```

从 value 重新编号，后续条目继续递增或递减。

### listed

```cpp
bool listed
```

false 时不显示标记，也不参与编号。
