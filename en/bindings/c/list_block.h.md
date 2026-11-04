---
title: "list_block.h"
---

# list_block.h <Badge type="info" text="Header" />

**Header:** `#include <hiyui/c/list_block.h>`

## Enums

### hiyui_list_marker_t

| Value | Description |
|---|---|
| `HIYUI_LIST_MARKER_INHERIT` = 0 |  |
| `HIYUI_LIST_MARKER_DISC` |  |
| `HIYUI_LIST_MARKER_CIRCLE` |  |
| `HIYUI_LIST_MARKER_SQUARE` |  |
| `HIYUI_LIST_MARKER_DECIMAL` |  |
| `HIYUI_LIST_MARKER_NONE` |  |

## Functions

### hiyui_list_block_props_init

```c
HIYUI_API void HIYUI_CALL hiyui_list_block_props_init(hiyui_list_block_props_t *out)
```

默认 Disc、start=1、indent=40，不倒序；NULL 无操作。

### hiyui_list_block_item_props_init

```c
HIYUI_API void HIYUI_CALL hiyui_list_block_item_props_init(hiyui_list_block_item_props_t *out)
```

默认继承标记、参与编号且不覆盖编号；NULL 无操作。

### hiyui_list_block_create

```c
HIYUI_API hiyui_widget_t *HIYUI_CALL hiyui_list_block_create(hiyui_widget_t *parent, const hiyui_list_block_props_t *props)
```

在 UI 线程创建文档列表，NULL props 使用默认值；无效输入或失败返回 NULL。

### hiyui_list_block_item_create

```c
HIYUI_API hiyui_widget_t *HIYUI_CALL hiyui_list_block_item_create(hiyui_widget_t *parent, const hiyui_list_block_item_props_t *props)
```

在 UI 线程创建列表条目，NULL props 使用默认值；无效输入或失败返回 NULL。

### hiyui_list_block_set_options

```c
HIYUI_API void HIYUI_CALL hiyui_list_block_set_options(hiyui_widget_t *widget, const hiyui_list_block_props_t *props)
```

替换编号规则，不重置内边距；NULL、失效对象或非法值无操作。

### hiyui_list_block_item_set_options

```c
HIYUI_API void HIYUI_CALL hiyui_list_block_item_set_options(hiyui_widget_t *widget, const hiyui_list_block_item_props_t *props)
```

替换条目标记和编号覆盖；NULL、失效对象或非法值无操作。

### hiyui_list_block_item_ordinal

```c
HIYUI_API int64_t HIYUI_CALL hiyui_list_block_item_ordinal(hiyui_widget_t *widget)
```

当前编号；NULL、失效、隐藏或不参与编号时返回 0。

### hiyui_list_block_item_marker

```c
HIYUI_API hiyui_list_marker_t HIYUI_CALL hiyui_list_block_item_marker(hiyui_widget_t *widget)
```

当前有效标记；NULL、失效、隐藏或不参与编号时返回 NONE。
