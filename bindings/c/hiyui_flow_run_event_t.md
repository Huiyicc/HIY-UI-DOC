---
title: "hiyui_flow_run_event_t"
---

# hiyui_flow_run_event_t <Badge type="info" text="结构体" />

**头文件：** `#include <hiyui/c/workflow.h>`

运行事件，仅在回调期间有效

## 公开成员

### kind

```c
hiyui_flow_run_event_kind_t kind
```

### container

```c
hiyui_widget_t * container
```

ContainerDone 或 ContainerFailed 的容器，其余为 NULL

### reason

```c
const char * reason
```

Failed 的原因，仅回调期间有效
