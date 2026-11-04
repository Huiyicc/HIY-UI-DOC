---
title: "html.h"
---

# html.h <Badge type="info" text="Header" />

**Header:** `#include <hiyui/c/html.h>`

本文件的 HTML API 均在 UI 线程调用。

## Enums

### hiyui_html_content_mode_t

| Value | Description |
|---|---|
| `HIYUI_HTML_CONTENT_NONE` = 0 |  |
| `HIYUI_HTML_CONTENT_TEXT` |  |
| `HIYUI_HTML_CONTENT_CHILDREN` |  |

### hiyui_html_load_policy_t

| Value | Description |
|---|---|
| `HIYUI_HTML_LOAD_STRICT` = 0 |  |
| `HIYUI_HTML_LOAD_WEB_IMPORT` |  |

### hiyui_html_diagnostic_action_t

| Value | Description |
|---|---|
| `HIYUI_HTML_ACTION_NONE` = 0 |  |
| `HIYUI_HTML_ACTION_USE_CONTAINER` |  |
| `HIYUI_HTML_ACTION_IGNORE_DECLARATION` |  |
| `HIYUI_HTML_ACTION_IGNORE_ELEMENT` |  |
| `HIYUI_HTML_ACTION_IGNORE_ATTRIBUTE` |  |

### hiyui_html_diagnostic_severity_t

| Value | Description |
|---|---|
| `HIYUI_HTML_DIAGNOSTIC_WARNING` = 0 |  |
| `HIYUI_HTML_DIAGNOSTIC_ERROR` |  |

### hiyui_html_diagnostic_code_t

| Value | Description |
|---|---|
| `HIYUI_HTML_INVALID_INPUT` = 0 |  |
| `HIYUI_HTML_UNSUPPORTED_SYNTAX` |  |
| `HIYUI_HTML_UNSUPPORTED_LAYOUT` |  |
| `HIYUI_HTML_UNSUPPORTED_PAINT` |  |
| `HIYUI_HTML_RESOURCE_UNAVAILABLE` |  |
| `HIYUI_HTML_DUPLICATE_ID` |  |
| `HIYUI_HTML_LIMIT_EXCEEDED` |  |
| `HIYUI_HTML_RUNTIME_FAILURE` |  |

### hiyui_html_image_kind_t

| Value | Description |
|---|---|
| `HIYUI_HTML_IMAGE_UNAVAILABLE` = 0 |  |
| `HIYUI_HTML_IMAGE_FILE` |  |
| `HIYUI_HTML_IMAGE_BYTES` |  |
| `HIYUI_HTML_IMAGE_PIXELS` |  |

## Type Aliases

### hiyui_html_layout_t

```c
typedef struct hiyui_html_layout_s hiyui_html_layout_t
```

### hiyui_html_resources_t

```c
typedef struct hiyui_html_resources_s hiyui_html_resources_t
```

### hiyui_html_profile_t

```c
typedef struct hiyui_html_profile_s hiyui_html_profile_t
```

### hiyui_html_component_factory_fn

```c
typedef void(HIYUI_CALL * hiyui_html_component_factory_fn) (hiyui_widget_t *parent, const hiyui_html_element_t *element, hiyui_html_component_result_t *out, void *user_data)
```

同步创建 parent 下的一个直接子组件并写入初始为空的 out；失败保留空根，加载器回滚子树。不得修改已有组件或保留参数；CSS 由加载器应用。

### hiyui_html_image_provider_fn

```c
typedef void(HIYUI_CALL * hiyui_html_image_provider_fn) (const hiyui_html_resource_request_t *request, hiyui_html_image_resource_t *out, void *user_data)
```

UI 线程同步回调，request/out 仅本次调用有效，不得修改或销毁宿主；out 初始为空资源。

### hiyui_html_stylesheet_provider_fn

```c
typedef void(HIYUI_CALL * hiyui_html_stylesheet_provider_fn) (const hiyui_html_resource_request_t *request, hiyui_html_stylesheet_resource_t *out, void *user_data)
```

UI 线程同步回调，不得修改或销毁宿主；request.max_pixels 为 0，out 初始不可用。

## Functions

### hiyui_html_profile_create

```c
HIYUI_API hiyui_html_profile_t *HIYUI_CALL hiyui_html_profile_create(const char *default_css, const hiyui_html_tag_mapping_t *tags, size_t count, void *user_data, hiyui_destroy_fn destroy)
```

复制标签和默认 CSS；文档 CSS 可覆盖默认 CSS，默认 CSS 不接受 !important。标签覆盖同名内置映射，重复标签或空工厂在加载时产生诊断。 标签工厂共享 user_data，配置句柄及保留工厂的页面根均清理后调用 destroy，创建失败也调用；不得反向持有页面。NULL CSS 为空，NULL tags 仅允许 count=0，创建失败返回 NULL。

### hiyui_html_profile_destroy

```c
HIYUI_API void HIYUI_CALL hiyui_html_profile_destroy(hiyui_html_profile_t *profile)
```

释放配置句柄，已挂载页面保留工厂上下文；NULL 无操作，非 NULL 只允许释放一次。

### hiyui_html_resources_create

```c
HIYUI_API hiyui_html_resources_t *HIYUI_CALL hiyui_html_resources_create(const char *base_url, hiyui_html_image_provider_fn image, hiyui_html_stylesheet_provider_fn stylesheet, void *user_data, hiyui_destroy_fn destroy)
```

复制绝对基准目录，须以 / 结尾；NULL 提供者读取本地文件。上下文共享至所有使用它的页面根清理，失败也调用 destroy。

### hiyui_html_resources_destroy

```c
HIYUI_API void HIYUI_CALL hiyui_html_resources_destroy(hiyui_html_resources_t *resources)
```

释放配置句柄，已加载页面继续持有配置；NULL 无操作，非 NULL 只允许释放一次。

### hiyui_html_layout_from_memory_with_resources

```c
HIYUI_API hiyui_html_layout_t *HIYUI_CALL hiyui_html_layout_from_memory_with_resources(hiyui_widget_t *parent, const char *html, size_t size, const hiyui_html_load_options_t *options, const hiyui_html_resources_t *resources)
```

使用资源配置同步加载；配置及输入在调用期间复制，resources 为 NULL 时使用默认资源行为。

### hiyui_html_layout_from_memory_with_profile

```c
HIYUI_API hiyui_html_layout_t *HIYUI_CALL hiyui_html_layout_from_memory_with_profile(hiyui_widget_t *parent, const char *html, size_t size, const hiyui_html_load_options_t *options, const hiyui_html_profile_t *profile, const hiyui_html_resources_t *resources)
```

同步复制输入与配置并挂载，失败回滚并保留诊断；NULL profile/resources 使用默认行为，加载后可释放配置句柄。其余契约同 from_memory。

### hiyui_html_layout_fragment

```c
HIYUI_API hiyui_rich_text_fragment_t *HIYUI_CALL hiyui_html_layout_fragment(const hiyui_html_layout_t *layout, const char *id)
```

按文档 ID 查询行内片段，返回须 destroy 的非拥有句柄；不存在、失效或 NULL 返回 NULL。

### hiyui_html_load_options_init

```c
HIYUI_API void HIYUI_CALL hiyui_html_load_options_init(hiyui_html_load_options_t *out)
```

填充默认加载选项；NULL 无操作。

### hiyui_html_diagnostic_init

```c
HIYUI_API void HIYUI_CALL hiyui_html_diagnostic_init(hiyui_html_diagnostic_t *out)
```

初始化诊断接收结构；NULL 无操作。

### hiyui_html_layout_from_memory

```c
HIYUI_API hiyui_html_layout_t *HIYUI_CALL hiyui_html_layout_from_memory(hiyui_widget_t *parent, const char *html, size_t size, const hiyui_html_load_options_t *options)
```

复制输入并同步挂载组件树，加载错误回滚本次创建并保留诊断。 options 为 NULL 时使用默认值；空输入及嵌入 NUL 产生 INVALID_INPUT。

**Returns:** 需 destroy 的查询句柄；功能关闭、无效父组件、无效结构版本、NULL 配合非零长度或无法分配句柄时返回 NULL。

### hiyui_html_layout_from_string

```c
HIYUI_API hiyui_html_layout_t *HIYUI_CALL hiyui_html_layout_from_string(hiyui_widget_t *parent, const char *html, const hiyui_html_load_options_t *options)
```

加载 NUL 结尾字符串，NULL 按空输入处理；其余契约同 from_memory。

### hiyui_html_layout_valid

```c
HIYUI_API int HIYUI_CALL hiyui_html_layout_valid(const hiyui_html_layout_t *layout)
```

根仍有效且当前无错误诊断时返回 1；NULL 返回 0。

### hiyui_html_layout_has_errors

```c
HIYUI_API int HIYUI_CALL hiyui_html_layout_has_errors(const hiyui_html_layout_t *layout)
```

当前诊断包含错误时返回 1；NULL 返回 0。

### hiyui_html_layout_root

```c
HIYUI_API hiyui_widget_t *HIYUI_CALL hiyui_html_layout_root(const hiyui_html_layout_t *layout)
```

返回借用的根组件；加载失败、根或宿主请求销毁后及 NULL 返回 NULL。

### hiyui_html_layout_get_by_id

```c
HIYUI_API hiyui_widget_t *HIYUI_CALL hiyui_html_layout_get_by_id(const hiyui_html_layout_t *layout, const char *id)
```

返回借用的 ID 组件；不存在、请求销毁后或任一参数为 NULL 时返回 NULL。

### hiyui_html_layout_diagnostic_count

```c
HIYUI_API size_t HIYUI_CALL hiyui_html_layout_diagnostic_count(const hiyui_html_layout_t *layout)
```

当前诊断数量；NULL 返回 0。

### hiyui_html_layout_get_diagnostic

```c
HIYUI_API int HIYUI_CALL hiyui_html_layout_get_diagnostic(const hiyui_html_layout_t *layout, size_t index, hiyui_html_diagnostic_t *out)
```

读取当前诊断；成功返回 1，NULL、越界或无效结构版本返回 0。

### hiyui_html_layout_destroy

```c
HIYUI_API void HIYUI_CALL hiyui_html_layout_destroy(hiyui_html_layout_t *layout)
```

释放查询句柄，不销毁组件树；NULL 无操作，非 NULL 句柄只允许释放一次。
