---
title: "hiyui_backdrop_t"
---

# hiyui_backdrop_t <Badge type="info" text="结构体" />

**头文件：** `#include <hiyui/c/style.h>`

## 公开成员

### blur_radius

```c
uint8_t blur_radius
```

### opacity

```c
uint8_t opacity
```

### tint

```c
uint32_t tint
```

### tint_opacity

```c
uint8_t tint_opacity
```

### sample_behind

```c
hiyui_bool_t sample_behind
```

通过样式应用时，TRUE 采样下方内容并保留组件背景；默认 FALSE 模糊显式背景，无显式背景时采样下方内容。
