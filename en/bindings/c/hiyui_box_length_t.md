---
title: "hiyui_box_length_t"
---

# hiyui_box_length_t <Badge type="info" text="Struct" />

**Header:** `#include <hiyui/c/box_layout.h>`

AUTO 表示自动尺寸、按内容确定的 Flex 最小尺寸、无限最大尺寸或分配剩余空间的外边距。

## Public Members

### unit

```c
hiyui_box_unit_t unit
```

### value

```c
float value
```

### offset

```c
float offset
```

单位换算后的逻辑像素偏移。

### minimum

```c
float minimum
```

### maximum

```c
float maximum
```

### has_minimum

```c
hiyui_bool_t has_minimum
```

TRUE 使用 minimum，否则无下界。

### has_maximum

```c
hiyui_bool_t has_maximum
```

TRUE 使用 maximum，否则无上界。
