---
title: "stylesheet.h"
---

# stylesheet.h <Badge type="info" text="Header" />

**Header:** `#include <hiyui/c/stylesheet.h>`

本文件的样式表 API 均在 UI 线程调用。

## Enums

### hiyui_stylesheet_severity_t

| Value | Description |
|---|---|
| `HIYUI_STYLESHEET_WARNING` = 0 |  |
| `HIYUI_STYLESHEET_ERROR` |  |

### hiyui_stylesheet_issue_code_t

| Value | Description |
|---|---|
| `HIYUI_STYLESHEET_INVALID_SYNTAX` = 0 |  |
| `HIYUI_STYLESHEET_UNSUPPORTED_SELECTOR` |  |
| `HIYUI_STYLESHEET_UNKNOWN_PROPERTY` |  |
| `HIYUI_STYLESHEET_INVALID_VALUE` |  |
| `HIYUI_STYLESHEET_FEATURE_DISABLED` |  |
| `HIYUI_STYLESHEET_LIMIT_EXCEEDED` |  |

## Type Aliases

### hiyui_stylesheet_result_t

```c
typedef struct hiyui_stylesheet_result_s hiyui_stylesheet_result_t
```

## Functions

### hiyui_stylesheet_issue_init

```c
HIYUI_API void HIYUI_CALL hiyui_stylesheet_issue_init(hiyui_stylesheet_issue_t *out)
```

初始化诊断接收结构；NULL 无操作。

### hiyui_stylesheet_issue_count

```c
HIYUI_API size_t HIYUI_CALL hiyui_stylesheet_issue_count(const hiyui_stylesheet_result_t *result)
```

当前诊断数量；NULL 返回 0。

### hiyui_stylesheet_get_issue

```c
HIYUI_API int HIYUI_CALL hiyui_stylesheet_get_issue(const hiyui_stylesheet_result_t *result, size_t index, hiyui_stylesheet_issue_t *out)
```

读取诊断，字符串由句柄借用，至下一次同句柄调用或句柄销毁前有效，空字段为 NULL；成功返回 1，NULL、越界或无效结构版本返回 0。

### hiyui_stylesheet_has_errors

```c
HIYUI_API int HIYUI_CALL hiyui_stylesheet_has_errors(const hiyui_stylesheet_result_t *result)
```

存在错误级别诊断时返回 1；NULL 返回 0。

### hiyui_stylesheet_result_destroy

```c
HIYUI_API void HIYUI_CALL hiyui_stylesheet_result_destroy(hiyui_stylesheet_result_t *result)
```

释放结果句柄，不影响组件样式；NULL 无操作，非 NULL 句柄只允许释放一次。
