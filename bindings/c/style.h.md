---
title: "style.h"
---

# style.h <Badge type="info" text="头文件" />

**头文件：** `#include <hiyui/c/style.h>`

C 版样式系统：Style / StyleSet / Border / Shadow / Gradient

## 枚举

### hiyui_border_side_t

| 值 | 说明 |
|---|---|
| `HIYUI_BORDER_SIDE_UNSET` = 0 |  |
| `HIYUI_BORDER_SIDE_TOP` = 1 |  |
| `HIYUI_BORDER_SIDE_RIGHT` = 2 |  |
| `HIYUI_BORDER_SIDE_BOTTOM` = 4 |  |
| `HIYUI_BORDER_SIDE_LEFT` = 8 |  |
| `HIYUI_BORDER_SIDE_ALL` = 15 |  |
| `HIYUI_BORDER_SIDE_NONE` = 16 |  |

### hiyui_shadow_side_t

| 值 | 说明 |
|---|---|
| `HIYUI_SHADOW_SIDE_NONE` = 0 |  |
| `HIYUI_SHADOW_SIDE_TOP` = 1 << 0 |  |
| `HIYUI_SHADOW_SIDE_RIGHT` = 1 << 1 |  |
| `HIYUI_SHADOW_SIDE_BOTTOM` = 1 << 2 |  |
| `HIYUI_SHADOW_SIDE_LEFT` = 1 << 3 |  |
| `HIYUI_SHADOW_SIDE_ALL` = HIYUI_SHADOW_SIDE_TOP \| HIYUI_SHADOW_SIDE_RIGHT \| HIYUI_SHADOW_SIDE_BOTTOM \| HIYUI_SHADOW_SIDE_LEFT |  |

阴影生效边缘位掩码。

### hiyui_shadow_placement_t

| 值 | 说明 |
|---|---|
| `HIYUI_SHADOW_PLACEMENT_OUTER` = 0 |  |
| `HIYUI_SHADOW_PLACEMENT_INSET` |  |

阴影相对组件边缘的位置。

### hiyui_grad_dir_t

| 值 | 说明 |
|---|---|
| `HIYUI_GRAD_DIR_NONE` = 0 |  |
| `HIYUI_GRAD_DIR_VERTICAL` |  |
| `HIYUI_GRAD_DIR_HORIZONTAL` |  |
| `HIYUI_GRAD_DIR_LINEAR` |  |
| `HIYUI_GRAD_DIR_RADIAL` |  |

### hiyui_bg_image_fit_t

| 值 | 说明 |
|---|---|
| `HIYUI_BG_IMAGE_FIT_NONE` = 0 |  |
| `HIYUI_BG_IMAGE_FIT_FILL` |  |
| `HIYUI_BG_IMAGE_FIT_CONTAIN` |  |
| `HIYUI_BG_IMAGE_FIT_COVER` |  |

### hiyui_bg_image_repeat_t

| 值 | 说明 |
|---|---|
| `HIYUI_BG_IMAGE_REPEAT_DEFAULT` = 0 |  |
| `HIYUI_BG_IMAGE_REPEAT_NONE` |  |
| `HIYUI_BG_IMAGE_REPEAT_BOTH` |  |
| `HIYUI_BG_IMAGE_REPEAT_X` |  |
| `HIYUI_BG_IMAGE_REPEAT_Y` |  |

### hiyui_bg_image_origin_t

| 值 | 说明 |
|---|---|
| `HIYUI_BG_IMAGE_ORIGIN_BORDER` = 0 |  |
| `HIYUI_BG_IMAGE_ORIGIN_PADDING` |  |
| `HIYUI_BG_IMAGE_ORIGIN_CONTENT` |  |

### hiyui_font_style_t

字体变体；UNSET 保留现有值，字体实现决定可用变体。

| 值 | 说明 |
|---|---|
| `HIYUI_FONT_STYLE_UNSET` = 0 |  |
| `HIYUI_FONT_STYLE_NORMAL` |  |
| `HIYUI_FONT_STYLE_BOLD` |  |
| `HIYUI_FONT_STYLE_ITALIC` |  |
| `HIYUI_FONT_STYLE_BOLD_ITALIC` |  |

## 类型别名

### hiyui_style_override_t

```c
typedef struct hiyui_style_override_s hiyui_style_override_t
```

## 函数

### hiyui_rgb

```c
static hiyui_rgba_t hiyui_rgb(uint32_t rgb)
```

Creates a color without an explicit alpha value.

### hiyui_rgba

```c
static hiyui_rgba_t hiyui_rgba(uint32_t rgb, uint8_t alpha)
```

Creates a color with an explicit alpha value.

### hiyui_style_spec_default

```c
HIYUI_API hiyui_style_spec_t HIYUI_CALL hiyui_style_spec_default(void)
```

### hiyui_style_spec_set_default

```c
HIYUI_API hiyui_style_spec_set_t HIYUI_CALL hiyui_style_spec_set_default(void)
```

### hiyui_style_override_create

```c
HIYUI_API hiyui_style_override_t *HIYUI_CALL hiyui_style_override_create(hiyui_widget_t *widget, const hiyui_style_spec_t *style)
```

在 UI 线程创建普通状态覆盖层；style 为 NULL 时为空覆盖，无效组件或分配失败返回 NULL。

### hiyui_style_override_set

```c
HIYUI_API void HIYUI_CALL hiyui_style_override_set(hiyui_style_override_t *layer, const hiyui_style_spec_t *style)
```

替换本层；NULL style 清空字段，失效句柄无操作；像素图片源在本层有效期间须存活。

### hiyui_style_override_reset

```c
HIYUI_API void HIYUI_CALL hiyui_style_override_reset(hiyui_style_override_t *layer)
```

移除本层并解除绑定；NULL 和重复调用无操作。

### hiyui_style_override_valid

```c
HIYUI_API int HIYUI_CALL hiyui_style_override_valid(const hiyui_style_override_t *layer)
```

层和组件均有效时返回 1；NULL 返回 0。

### hiyui_style_override_destroy

```c
HIYUI_API void HIYUI_CALL hiyui_style_override_destroy(hiyui_style_override_t *layer)
```

移除覆盖并释放句柄；NULL 无操作，非 NULL 句柄只允许释放一次。

### hiyui_style_default

```c
HIYUI_API hiyui_style_t HIYUI_CALL hiyui_style_default(void)
```

返回零初始化的 style

### hiyui_style_set_default

```c
HIYUI_API hiyui_style_set_t HIYUI_CALL hiyui_style_set_default(void)
```

返回零初始化的 style_set
