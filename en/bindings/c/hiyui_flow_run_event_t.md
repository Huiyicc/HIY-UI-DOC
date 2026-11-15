---
title: "hiyui_flow_run_event_t"
---

# hiyui_flow_run_event_t <Badge type="info" text="Struct" />

**Header:** `#include <hiyui/c/workflow.h>`

Run event, valid only during the callback

## Public Members

### kind

```c
hiyui_flow_run_event_kind_t kind
```

### container

```c
hiyui_widget_t * container
```

Container for ContainerDone or ContainerFailed, otherwise NULL

### reason

```c
const char * reason
```

Reason for Failed, valid only during the callback
