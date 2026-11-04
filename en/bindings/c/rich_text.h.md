---
title: "rich_text.h"
---

# rich_text.h <Badge type="info" text="Header" />

**Header:** `#include <hiyui/c/rich_text.h>`

## Enums

### hiyui_rich_white_space_t

| Value | Description |
|---|---|
| `HIYUI_RICH_WHITE_SPACE_NORMAL` = 0 |  |
| `HIYUI_RICH_WHITE_SPACE_NO_WRAP` |  |
| `HIYUI_RICH_WHITE_SPACE_PRE` |  |
| `HIYUI_RICH_WHITE_SPACE_PRE_WRAP` |  |
| `HIYUI_RICH_WHITE_SPACE_PRE_LINE` |  |

## Type Aliases

### hiyui_rich_text_fragment_t

```c
typedef struct hiyui_rich_text_fragment_s hiyui_rich_text_fragment_t
```

### hiyui_rich_text_fragment_fn

```c
typedef void(HIYUI_CALL * hiyui_rich_text_fragment_fn) (const hiyui_rich_text_fragment_t *fragment, void *user_data)
```

fragment 仅在回调期间借用，跨调用保留须 clone。

## Functions

### hiyui_rich_text_props_init

```c
HIYUI_API void HIYUI_CALL hiyui_rich_text_props_init(hiyui_rich_text_props_t *out)
```

初始化自动宽度、主题字号颜色及左对齐；NULL 无操作。

### hiyui_rich_text_style_init

```c
HIYUI_API void HIYUI_CALL hiyui_rich_text_style_init(hiyui_rich_text_style_t *out)
```

初始化继承字符颜色、不透明、普通空白处理及零外边距；NULL 无操作。

### hiyui_rich_text_create

```c
HIYUI_API hiyui_widget_t *HIYUI_CALL hiyui_rich_text_create(hiyui_widget_t *parent, const hiyui_rich_text_props_t *props)
```

在 UI 线程创建富文本展示组件；无效父组件、属性或创建失败返回 NULL。

### hiyui_rich_text_set_content

```c
HIYUI_API int HIYUI_CALL hiyui_rich_text_set_content(hiyui_widget_t *widget, const hiyui_rich_text_run_t *runs, size_t run_count, const hiyui_rich_text_span_t *spans, size_t span_count)
```

复制并替换内容，成功返回 1；旧片段失效，未保留的直属行内组件被销毁；NULL 数组仅允许零数量。

### hiyui_rich_text_set_formats

```c
HIYUI_API int HIYUI_CALL hiyui_rich_text_set_formats(hiyui_widget_t *widget, const hiyui_rich_text_style_t *styles, size_t count)
```

按 run 顺序替换格式并保留片段；无效输入或数量不匹配返回 0。

### hiyui_rich_text_copy_text

```c
HIYUI_API size_t HIYUI_CALL hiyui_rich_text_copy_text(hiyui_widget_t *widget, char *buffer, size_t capacity)
```

返回 UTF-8 所需字节数，不含 NUL；buffer 非空时写入至多 capacity-1 字节并终止；失效返回 0。

### hiyui_rich_text_get_fragment

```c
HIYUI_API hiyui_rich_text_fragment_t *HIYUI_CALL hiyui_rich_text_get_fragment(hiyui_widget_t *widget, const char *id)
```

返回须 destroy 的非拥有片段句柄；未找到或失效返回 NULL。

### hiyui_rich_text_fragment_at

```c
HIYUI_API hiyui_rich_text_fragment_t *HIYUI_CALL hiyui_rich_text_fragment_at(hiyui_widget_t *widget, int x, int y)
```

命中相对组件左上角的物理像素点，返回须 destroy 的句柄；未命中返回 NULL。

### hiyui_rich_text_fragment_clone

```c
HIYUI_API hiyui_rich_text_fragment_t *HIYUI_CALL hiyui_rich_text_fragment_clone(const hiyui_rich_text_fragment_t *fragment)
```

复制查询引用；返回须 destroy 的句柄，NULL 或失效返回 NULL。

### hiyui_rich_text_fragment_valid

```c
HIYUI_API int HIYUI_CALL hiyui_rich_text_fragment_valid(const hiyui_rich_text_fragment_t *fragment)
```

内容和组件仍有效时返回 1；NULL 返回 0。

### hiyui_rich_text_fragment_owner

```c
HIYUI_API hiyui_widget_t *HIYUI_CALL hiyui_rich_text_fragment_owner(const hiyui_rich_text_fragment_t *fragment)
```

返回借用的所属组件，失效或 NULL 返回 NULL。

### hiyui_rich_text_fragment_id

```c
HIYUI_API const char *HIYUI_CALL hiyui_rich_text_fragment_id(const hiyui_rich_text_fragment_t *fragment)
```

借用字符串至同一句柄下一次字符串查询或销毁；NULL 或失效返回 NULL。

### hiyui_rich_text_fragment_href

```c
HIYUI_API const char *HIYUI_CALL hiyui_rich_text_fragment_href(const hiyui_rich_text_fragment_t *fragment)
```

借用链接目标至同一句柄下一次字符串查询或销毁；NULL 或失效返回 NULL。

### hiyui_rich_text_fragment_text

```c
HIYUI_API const char *HIYUI_CALL hiyui_rich_text_fragment_text(const hiyui_rich_text_fragment_t *fragment)
```

借用纯文本至同一句柄下一次字符串查询或销毁；NULL 或失效返回 NULL。

### hiyui_rich_text_fragment_bounds

```c
HIYUI_API size_t HIYUI_CALL hiyui_rich_text_fragment_bounds(const hiyui_rich_text_fragment_t *fragment, hiyui_rect_t *out, size_t capacity)
```

返回矩形总数，out 非空时复制至多 capacity 项；坐标相对组件左上角，单位物理像素。

### hiyui_rich_text_fragment_destroy

```c
HIYUI_API void HIYUI_CALL hiyui_rich_text_fragment_destroy(hiyui_rich_text_fragment_t *fragment)
```

释放查询句柄，不销毁组件；NULL 无操作，借用回调参数不得释放。

### hiyui_rich_text_on_fragment_click

```c
HIYUI_API int HIYUI_CALL hiyui_rich_text_on_fragment_click(hiyui_widget_t *widget, hiyui_rich_text_fragment_fn callback, void *user_data, hiyui_destroy_fn destroy, hiyui_event_handle_t **out_handle)
```

订阅片段点击；返回 1 表示成功；out_handle 可为 NULL，否则须指向 NULL；destroy 在解绑、销毁或注册失败时释放 user_data。
