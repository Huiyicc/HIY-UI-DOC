---
title: "hiyui_bg_fill_t"
---

# hiyui_bg_fill_t <Badge type="info" text="结构体" />

**头文件：** `#include <hiyui/c/style.h>`

## 公开成员

### color

```c
uint32_t color
```

### gradient

```c
hiyui_gradient_t gradient
```

### layers

```c
hiyui_gradient_t layers
```

从前到后的渐变层。

### layer_count

```c
int layer_count
```

正数指定层数，最多四层；其他值不覆盖。
