---
title: "BoxLength"
---

# BoxLength <Badge type="info" text="Struct" />

**Header:** `#include <hiyui/core/box_layout.h>`

**Namespace:** `hiyui`

Auto 表示自动尺寸；Flex 子项最小尺寸按内容确定，最大尺寸不限制，外边距分配剩余空间。

## Public Members

### offset

```cpp
float offset
```

在单位换算后加上的逻辑像素；Auto 时不使用。

### minimum

```cpp
float minimum
```

换算结果的逻辑像素下界；负无穷表示不限制。

### maximum

```cpp
float maximum
```

换算结果的逻辑像素上界；正无穷表示不限制，下界高于上界时下界生效。
