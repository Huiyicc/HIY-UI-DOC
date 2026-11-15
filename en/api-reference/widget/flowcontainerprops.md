---
title: "FlowContainerProps"
---

# FlowContainerProps <Badge type="info" text="Struct" />

**Header:** `#include <hiyui/widget/workflow/flow_container.h>`

**Namespace:** `hiyui`

Static configuration of a workflow container

Sizes and coordinates are theme logical pixels.

## Public Members

### title

```cpp
const char * title
```

Title text, copied on construction; a null pointer shows an empty title

### header

```cpp
uint32_t header
```

Header color; HIYUI_DEFAULT follows the theme primary

### bg

```cpp
uint32_t bg
```

Body background; HIYUI_DEFAULT follows the theme

### width

```cpp
int width
```

Body width

### x

```cpp
int x
```

Canvas world X

### y

```cpp
int y
```

Canvas world Y
