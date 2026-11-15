---
title: "hiyui_flow_value_t"
---

# hiyui_flow_value_t <Badge type="info" text="Struct" />

**Header:** `#include <hiyui/c/workflow.h>`

Flow value. string_value is valid only inside the owning callback; when passed to hiyui_flow_ctx_set_output the pointer only needs to outlive that call.

## Public Members

### type

```c
hiyui_flow_value_type_t type
```

### int32_value

```c
int32_t int32_value
```

### double_value

```c
double double_value
```

### bool_value

```c
hiyui_bool_t bool_value
```

### string_value

```c
const char * string_value
```
