---
title: "FlowEndpoint"
---

# FlowEndpoint <Badge type="info" text="Struct" />

**Header:** `#include <hiyui/widget/workflow/workflow_types.h>`

**Namespace:** `hiyui`

Wire endpoint pointing to one input or output port of a container

Endpoints are resolved at the connect call; the wrapper's later lifetime does not affect the wire.

## Public Members

### container

```cpp
FlowContainer * container
```

Target container

### index

```cpp
uint16_t index
```

Port index starting from 0

### output

```cpp
bool output
```

true for an output port
