---
title: "ImageBuffer"
---

# ImageBuffer <Badge type="info" text="Class" />

**Header:** `#include <hiyui/misc/image_buffer.h>`

**Namespace:** `hiyui`

32-bit pixel image resource with library-owned storage

create copies pixels from the caller buffer; rows are laid out top to bottom, width × 4 bytes per row, with no row padding. After copy or move the internal descriptor still points to its own storage.



**See also:** Image::src(const ImageBuffer &amp;)


**See also:** `SystemTray::create`

## Public Methods

### ImageBuffer

```cpp
ImageBuffer(const ImageBuffer &other)
```

Deep-copies the pixels; the descriptor points to new storage

### operator=

```cpp
ImageBuffer & operator=(const ImageBuffer &other)
```

Deep-copies the pixels; the descriptor points to new storage

### valid

```cpp
bool valid() const
```

Whether a valid bitmap is held

### width

```cpp
uint32_t width() const
```

Bitmap width in pixels; 0 for an empty resource

### height

```cpp
uint32_t height() const
```

Bitmap height in pixels; 0 for an empty resource

## Static Methods

### create

```cpp
static ImageBuffer create(uint32_t width, uint32_t height, PixelFormat format, const uint8_t *pixels, size_t byteCount)
```

Creates a resource from caller pixels

Width in pixels, must be greater than 0 Height in pixels, must be greater than 0 Pixel memory layout Address of the first pixel byte Must equal width × height × 4 Returns an empty resource with valid() false when arguments are inconsistent or the total byte count exceeds the 32-bit descriptor range; oversized allocation failure throws with standard library semantics.

### decode

```cpp
static ImageBuffer decode(const uint8_t *data, size_t byteCount, size_t maxPixels=4 *1024 *1024)
```

在 UI 线程同步解码为像素快照，格式取决于已启用的图片解码器，输入仅在调用期间借用。

| Parameter | Description |
|---|---|
| `maxPixels` | 最大宽乘高；超出像素或图片描述符尺寸限制时抛出 std::length_error，解码失败返回空资源。 |

### svg

```cpp
static ImageBuffer svg(std::string_view source, uint32_t width=0, uint32_t height=0, size_t maxPixels=4 *1024 *1024)
```

将 SVG 同步光栅化为像素快照，输入仅在调用期间借用。

| Parameter | Description |
|---|---|
| `width` | 像素宽度，0 使用 SVG 固有宽度。 |
| `height` | 像素高度，0 使用 SVG 固有高度。 |
| `maxPixels` | 最大宽乘高；超出限制抛出 std::length_error，无效 SVG 返回空资源。 |
