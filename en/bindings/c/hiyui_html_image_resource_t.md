---
title: "hiyui_html_image_resource_t"
---

# hiyui_html_image_resource_t <Badge type="info" text="Struct" />

**Header:** `#include <hiyui/c/html.h>`

按 kind 使用 path、data/size 或 image；值由提供者借出，至同一提供者下次调用或上下文销毁前须有效。

## Public Members

### kind

```c
hiyui_html_image_kind_t kind
```

### path

```c
const char * path
```

### data

```c
const uint8_t * data
```

### size

```c
size_t size
```

### image

```c
const hiyui_image_buffer_t * image
```
