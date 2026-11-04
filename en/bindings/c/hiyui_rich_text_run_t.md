---
title: "hiyui_rich_text_run_t"
---

# hiyui_rich_text_run_t <Badge type="info" text="Struct" />

**Header:** `#include <hiyui/c/rich_text.h>`

text、widget、line_break 互斥；输入在 set_content 期间复制，widget 必须是直接子组件。

## Public Members

### text

```c
const char * text
```

### style

```c
hiyui_rich_text_style_t style
```

### widget

```c
hiyui_widget_t * widget
```

### line_break

```c
hiyui_bool_t line_break
```
