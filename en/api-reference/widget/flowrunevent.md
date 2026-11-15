---
title: "FlowRunEvent"
---

# FlowRunEvent <Badge type="info" text="Struct" />

**Header:** `#include <hiyui/widget/workflow/workflow.h>`

**Namespace:** `hiyui`

Run event payload, valid only during the callback.

## Public Members

### container

```cpp
FlowContainer * container
```

Container for ContainerDone or ContainerFailed, otherwise null

### reason

```cpp
const char * reason
```

Reason for Failed
