---
title: "hiyui_html_diagnostic_t"
---

# hiyui_html_diagnostic_t <Badge type="info" text="Struct" />

**Header:** `#include <hiyui/c/html.h>`

使用 hiyui_html_diagnostic_init 初始化。 字符串由句柄借用，至下一次同句柄 get_diagnostic 调用或句柄销毁前有效；空字段为 NULL。

## Public Members

### struct_size

```c
size_t struct_size
```

### abi_version

```c
uint32_t abi_version
```

### severity

```c
hiyui_html_diagnostic_severity_t severity
```

### code

```c
hiyui_html_diagnostic_code_t code
```

### element

```c
const char * element
```

### property

```c
const char * property
```

### message

```c
const char * message
```

### source

```c
const char * source
```

### value

```c
const char * value
```

### action

```c
hiyui_html_diagnostic_action_t action
```
