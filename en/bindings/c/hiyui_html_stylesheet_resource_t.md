---
title: "hiyui_html_stylesheet_resource_t"
---

# hiyui_html_stylesheet_resource_t <Badge type="info" text="Struct" />

**Header:** `#include <hiyui/c/html.h>`

data 为 UTF-8 CSS，available=TRUE 时空文本有效；借用至同一提供者下次调用或上下文销毁。

## Public Members

### data

```c
const char * data
```

### size

```c
size_t size
```

### available

```c
hiyui_bool_t available
```
