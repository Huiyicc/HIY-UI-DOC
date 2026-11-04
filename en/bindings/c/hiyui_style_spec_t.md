---
title: "hiyui_style_spec_t"
---

# hiyui_style_spec_t <Badge type="info" text="Struct" />

**Header:** `#include <hiyui/c/style.h>`

Style that can keep unset values, zeros, and alpha; initialize with hiyui_style_spec_default. A color rgb of HIYUI_NONE leaves the value unset; integer sizes, opacity, and transition_ms are left unset when HIYUI_NONE_INT, and line_height when negative. Sizes are in logical pixels, opacity ranges over [0,255], transition_ms is in milliseconds, and line_height is a font size multiplier. bg_image.src borrows image data or a path; the apply_style_spec functions copy the path, and the caller keeps image data valid.

## Public Members

### color

```c
hiyui_rgba_t color
```

### font_size

```c
int font_size
```

### line_height

```c
float line_height
```

### src

```c
const void * src
```

### fit

```c
hiyui_bg_image_fit_t fit
```

### opacity

```c
uint8_t opacity
```

### recolor

```c
hiyui_rgba_t recolor
```

### recolor_opa

```c
uint8_t recolor_opa
```

### tiled

```c
int tiled
```

### width

```c
hiyui_box_length_t width
```

### height

```c
hiyui_box_length_t height
```

### position_x

```c
hiyui_box_length_t position_x
```

### position_y

```c
hiyui_box_length_t position_y
```

### repeat

```c
hiyui_bg_image_repeat_t repeat
```

### origin

```c
hiyui_bg_image_origin_t origin
```

### logical_size

```c
hiyui_bool_t logical_size
```

### clear

```c
hiyui_bool_t clear
```

### bg_image

```c
struct hiyui_style_spec_t::@151311204022323304361307015371213365067116341024 bg_image
```

### gradient

```c
hiyui_gradient_t gradient
```

### layers

```c
hiyui_gradient_t layers
```

### layer_count

```c
int layer_count
```

-1 不覆盖，0 清除，1 至 4 指定层数。

### bg_fill

```c
struct hiyui_style_spec_t::@140272030346300046206225016050204112277364225122 bg_fill
```

### blur_radius

```c
int blur_radius
```

### tint

```c
hiyui_rgba_t tint
```

### tint_opacity

```c
uint8_t tint_opacity
```

### sample_behind

```c
hiyui_bool_t sample_behind
```

TRUE 采样下方内容并保留组件背景；默认 FALSE 模糊显式背景，无显式背景时采样下方内容。

### backdrop

```c
struct hiyui_style_spec_t::@346236375301345165214373057133025142354142120331 backdrop
```

### overlay

```c
hiyui_rgba_t overlay
```

### radius

```c
int radius
```

### pad_h

```c
int pad_h
```

### pad_v

```c
int pad_v
```

### margin_h

```c
int margin_h
```

### margin_v

```c
int margin_v
```

### opacity

```c
int opacity
```

### transition_ms

```c
int transition_ms
```

### width

```c
int width
```

### sides

```c
hiyui_border_side_t sides
```

### border

```c
struct hiyui_style_spec_t::@172245010203171306234316061246157353270326352202 border
```

### offset_x

```c
int offset_x
```

### offset_y

```c
int offset_y
```

### blur

```c
int blur
```

### sides

```c
uint8_t sides
```

### placement

```c
hiyui_shadow_placement_t placement
```

### spread

```c
int spread
```

### shadow

```c
struct hiyui_style_spec_t::@201160202205052122023223367377244137116266370276 shadow
```

### font_style

```c
hiyui_font_style_t font_style
```

### line_height_px

```c
float line_height_px
```

绝对逻辑行高，有限值 0 至 1000000；负值不设置，0 恢复字体行高，同时设置非负 line_height 时使用倍率行高。
