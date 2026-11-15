---
title: "FlowRunEvent"
---

# FlowRunEvent <Badge type="info" text="结构体" />

**头文件：** `#include <hiyui/widget/workflow/workflow.h>`

**命名空间：** `hiyui`

运行事件参数，仅在回调期间有效。

## 公开成员

### container

```cpp
FlowContainer * container
```

ContainerDone 或 ContainerFailed 的容器，其余为空

### reason

```cpp
const char * reason
```

Failed 的原因
