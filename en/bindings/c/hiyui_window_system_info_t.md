---
title: "hiyui_window_system_info_t"
---

# hiyui_window_system_info_t <Badge type="info" text="Struct" />

**Header:** `#include <hiyui/c/app.h>`

当前平台屏幕与窗口能力快照。

## Public Members

### screen_width

```c
int screen_width
```

### screen_height

```c
int screen_height
```

物理像素。

### dpi_scale

```c
float dpi_scale
```

逻辑像素到物理像素的缩放。

### has_window_manager

```c
int has_window_manager
```

非零表示支持独立系统窗口。
