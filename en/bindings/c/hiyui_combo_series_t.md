---
title: "hiyui_combo_series_t"
---

# hiyui_combo_series_t <Badge type="info" text="Struct" />

**Header:** `#include <hiyui/c/chart.h>`

使用 hiyui_combo_series_init 初始化；数值原样应用，颜色 HIYUI_DEFAULT 使用调色板。

## Public Members

### type

```c
hiyui_combo_series_type_t type
```

### name

```c
const char * name
```

### color

```c
uint32_t color
```

### y_axis

```c
hiyui_combo_y_axis_t y_axis
```

### visible

```c
hiyui_bool_t visible
```

### line_width

```c
int line_width
```

逻辑像素，必须大于零。

### show_points

```c
hiyui_bool_t show_points
```

### point_radius

```c
int point_radius
```

逻辑像素，非负。

### area_fill

```c
hiyui_bool_t area_fill
```

### area_opacity

```c
uint8_t area_opacity
```
