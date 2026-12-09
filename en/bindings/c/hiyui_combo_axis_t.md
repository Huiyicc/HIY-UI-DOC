---
title: "hiyui_combo_axis_t"
---

# hiyui_combo_axis_t <Badge type="info" text="Struct" />

**Header:** `#include <hiyui/c/chart.h>`

坐标轴配置；使用 hiyui_combo_axis_init 初始化，文字在调用时复制。

## Public Members

### min

```c
int32_t min
```

### max

```c
int32_t max
```

### auto_range

```c
hiyui_bool_t auto_range
```

自动范围忽略 min/max；手动范围要求 min &lt; max。

### label

```c
const char * label
```

### unit

```c
const char * unit
```
