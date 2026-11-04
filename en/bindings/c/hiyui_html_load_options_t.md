---
title: "hiyui_html_load_options_t"
---

# hiyui_html_load_options_t <Badge type="info" text="Struct" />

**Header:** `#include <hiyui/c/html.h>`

使用 hiyui_html_load_options_init 初始化；输入、节点和深度上限须非零。

## Public Members

### struct_size

```c
size_t struct_size
```

### abi_version

```c
uint32_t abi_version
```

### max_bytes

```c
size_t max_bytes
```

输入字节上限，默认 1048576。

### max_nodes

```c
size_t max_nodes
```

语义节点上限，包含匿名文本节点，默认 4096。

### max_depth

```c
size_t max_depth
```

元素深度上限，根深度为 0，默认 64。

### max_resource_bytes

```c
size_t max_resource_bytes
```

CSS 与图片累计字节上限，默认 8388608。

### max_image_pixels

```c
size_t max_image_pixels
```

累计解码像素上限，默认 4194304。

### policy

```c
hiyui_html_load_policy_t policy
```
