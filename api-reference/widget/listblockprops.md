---
title: "ListBlockProps"
---

# ListBlockProps <Badge type="info" text="结构体" />

**头文件：** `#include <hiyui/widget/list_block.h>`

**命名空间：** `hiyui`

## 公开成员

### marker

```cpp
ListMarker marker
```

Inherit 使用 Disc。

### startFromCount

```cpp
bool startFromCount
```

使用当前可见直接条目数作为起始编号，覆盖 start。

### indent

```cpp
int indent
```

初始左内边距，0 至 1000000 逻辑像素；可由 boxLayout 的 padding 覆盖。
