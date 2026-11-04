---
title: "image_buffer.h"
---

# image_buffer.h <Badge type="info" text="Header" />

**Header:** `#include <hiyui/c/image_buffer.h>`

## Enums

### hiyui_pixel_format_t

Four bytes per pixel in B, G, R, A order. alpha is straight alpha.

| Value | Description |
|---|---|
| `HIYUI_PIXEL_XRGB8888` = 0 |  |
| `HIYUI_PIXEL_ARGB8888` |  |

## Type Aliases

### hiyui_image_buffer_t

```c
typedef struct hiyui_image_buffer_s hiyui_image_buffer_t
```

## Functions

### hiyui_image_buffer_create

```c
HIYUI_API hiyui_image_buffer_t *HIYUI_CALL hiyui_image_buffer_create(uint32_t width, uint32_t height, hiyui_pixel_format_t format, const uint8_t *pixels, size_t byte_count)
```

Creates an image by copying pixels. Rows run top-down with no padding between rows.

Must equal width × height × 4; width and height must be greater than 0. Returns NULL on invalid arguments. A successful handle must be released with hiyui_image_buffer_destroy.

### hiyui_image_buffer_decode

```c
HIYUI_API hiyui_image_buffer_t *HIYUI_CALL hiyui_image_buffer_decode(const uint8_t *data, size_t size, size_t max_pixels)
```

在 UI 线程同步解码，输入仅借用至返回；无效输入、超出 max_pixels 或失败返回 NULL，成功句柄须 destroy。

### hiyui_image_buffer_svg

```c
HIYUI_API hiyui_image_buffer_t *HIYUI_CALL hiyui_image_buffer_svg(const char *source, size_t size, uint32_t width, uint32_t height, size_t max_pixels)
```

同步光栅化 SVG，width/height 为物理像素，0 使用固有尺寸；输入仅借用至返回，失败返回 NULL，成功句柄须 destroy。

### hiyui_image_set_buffer

```c
HIYUI_API int HIYUI_CALL hiyui_image_set_buffer(hiyui_widget_t *widget, const hiyui_image_buffer_t *image)
```

在 UI 线程复制像素到 Image；NULL image 清除，返回 1 表示成功，调用后可释放图片句柄。

### hiyui_image_buffer_width

```c
HIYUI_API uint32_t HIYUI_CALL hiyui_image_buffer_width(const hiyui_image_buffer_t *image)
```

Returns the width in physical pixels; NULL returns 0.

### hiyui_image_buffer_height

```c
HIYUI_API uint32_t HIYUI_CALL hiyui_image_buffer_height(const hiyui_image_buffer_t *image)
```

Returns the height in physical pixels; NULL returns 0.

### hiyui_image_buffer_destroy

```c
HIYUI_API void HIYUI_CALL hiyui_image_buffer_destroy(hiyui_image_buffer_t *image)
```

Releases the resources. NULL is safe; a non-NULL handle can be released only once.
