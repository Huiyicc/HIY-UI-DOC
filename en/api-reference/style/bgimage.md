---
title: "BgImage"
---

# BgImage <Badge type="info" text="Struct" />

**Header:** `#include <hiyui/style/style.h>`

**Namespace:** `hiyui`

Background image Ordinary background scaling on each axis is clamped to 1/256 through 65535/256 and quantized in steps of 1/256.

## Public Members

### src

```cpp
const void * src
```

Image source, file path (const char*) or lv_image_dsc_t*

### fit

```cpp
BgImageFit fit
```

Scaling mode

### opacity

```cpp
uint8_t opacity
```

Background image opacity [0,255]

### recolor

```cpp
RGBA recolor
```

Recolor color

### recolorOpa

```cpp
uint8_t recolorOpa
```

Recolor opacity [0,255]

### tiled

```cpp
bool tiled
```

Whether tiled

### width

```cpp
BoxLength width
```

Auto 使用固有宽度或按高度保持比例；指定尺寸覆盖 fit，范围为 0 至 1000000，Pixel 为逻辑像素。

### height

```cpp
BoxLength height
```

Auto 使用固有高度或按宽度保持比例；范围为 0 至 1000000，Percent 相对于定位区域，Pixel 为逻辑像素。

### positionX

```cpp
BoxLength positionX
```

Percent 相对于区域宽度减图片宽度；Pixel 为逻辑偏移；Auto 居中，平铺时从左端开始；绝对值不超过 1000000。

### positionY

```cpp
BoxLength positionY
```

Percent 相对于区域高度减图片高度；Pixel 为逻辑偏移；Auto 居中，平铺时从顶端开始；绝对值不超过 1000000。

### logicalSize

```cpp
bool logicalSize
```

true 时固有像素尺寸随 DPI 缩放。

### clear

```cpp
bool clear
```

src 为空且为 true 时显式清除下层背景图片。
