---
title: "hiyui_box_layout_t"
---

# hiyui_box_layout_t <Badge type="info" text="Struct" />

**Header:** `#include <hiyui/c/box_layout.h>`

组件盒模型及 Flex 配置，使用 hiyui_box_layout_init 初始化。 AUTO 宽度占满块布局可用空间，高度随内容；百分比高度需要已确定的父级高度。 padding 的 AUTO 保留组件内边距；border_box 为 FALSE 时尺寸不含边框和内边距。 尺寸和内边距的基础值须非负，外边距和偏移可为负；启用的数值须有限且绝对值不超过 1000000。 grow/shrink 与间距须非负；布尔 DEFAULT 使用初始化默认值。

## Public Members

### width

```c
hiyui_box_length_t width
```

### height

```c
hiyui_box_length_t height
```

### min_width

```c
hiyui_box_length_t min_width
```

### min_height

```c
hiyui_box_length_t min_height
```

### max_width

```c
hiyui_box_length_t max_width
```

### max_height

```c
hiyui_box_length_t max_height
```

### basis

```c
hiyui_box_length_t basis
```

### padding

```c
hiyui_box_edges_t padding
```

### margin

```c
hiyui_box_edges_t margin
```

### grow

```c
float grow
```

### shrink

```c
float shrink
```

### order

```c
int order
```

Flex 内按升序排列，相同值保留进入该父级时的顺序。

### flow

```c
hiyui_box_flow_t flow
```

### main_align

```c
hiyui_box_align_t main_align
```

### cross_align

```c
hiyui_box_align_t cross_align
```

### self_align

```c
hiyui_box_align_t self_align
```

### line_align

```c
hiyui_box_align_t line_align
```

### overflow

```c
hiyui_box_overflow_t overflow
```

### reverse

```c
hiyui_bool_t reverse
```

### wrap

```c
hiyui_bool_t wrap
```

### wrap_reverse

```c
hiyui_bool_t wrap_reverse
```

### basis_content

```c
hiyui_bool_t basis_content
```

### border_box

```c
hiyui_bool_t border_box
```

### row_gap

```c
float row_gap
```

Flex 行间距，逻辑像素；COLUMN 中为相邻子项间距。

### column_gap

```c
float column_gap
```

Flex 列间距，逻辑像素；ROW 中为相邻子项间距。

### margin_collapse

```c
hiyui_box_margin_collapse_t margin_collapse
```

### overflow_x

```c
hiyui_box_overflow_t overflow_x
```

### overflow_y

```c
hiyui_box_overflow_t overflow_y
```

### position

```c
hiyui_box_position_t position
```

### inset

```c
hiyui_box_edges_t inset
```

相对定位偏移或相对直接父级内边框的绝对定位；AUTO 表示未指定。
