---
title: "hiyui_button_props_t"
---

# hiyui_button_props_t <Badge type="info" text="Struct" />

**Header:** `#include <hiyui/c/basic.h>`

## Public Members

### text

```c
const char * text
```

### icon_codepoint

```c
uint32_t icon_codepoint
```

### variant

```c
hiyui_btn_variant_t variant
```

### width

```c
int width
```

### height

```c
int height
```

### bg

```c
uint32_t bg
```

### text_color

```c
uint32_t text_color
```

### font_size

```c
int font_size
```

### radius

```c
uint32_t radius
```

### underline

```c
hiyui_bool_t underline
```

### icon_src

```c
const void * icon_src
```

### icon_size

```c
uint32_t icon_size
```

### icon_style

```c
hiyui_font_icon_style_t icon_style
```

### normal_src

```c
const void * normal_src
```

### hovered_src

```c
const void * hovered_src
```

### pressed_src

```c
const void * pressed_src
```

### disabled_src

```c
const void * disabled_src
```

### fit

```c
hiyui_image_fit_t fit
```

HIYUI_IMAGE_FIT_DEFAULT uses Stretch.

### text_overflow

```c
hiyui_text_overflow_t text_overflow
```

默认 WRAP，控制按钮内部文字。
