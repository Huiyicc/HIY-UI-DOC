---
title: "FlowCtx"
---

# FlowCtx <Badge type="info" text="类" />

**头文件：** `#include <hiyui/widget/workflow/workflow.h>`

**命名空间：** `hiyui`

容器事件上下文，仅在事件同步派发期间有效

由执行器在派发 onStart 和 onExecute 时构造。

## 公开方法

### input

```cpp
FlowValue input(int index) const
```

读取本次运行到达的输入端口值，负值、越界或未到达返回 None。

### input

```cpp
FlowValue input(const char *name) const
```

按端口名读取输入，重名取首个，未找到返回 None。

### setOutput

```cpp
void setOutput(int index, FlowValue value)
```

写输出端口值，事件返回后沿连线传播；负值或越界无操作。

### fail

```cpp
void fail(const char *reason)
```

标记失败并中止本次运行。

### container

```cpp
FlowContainer container() const
```

当前容器的临时包装，仅在本表达式内使用。

### failureReason

```cpp
const char * failureReason() const
```

失败原因，未标记失败返回 nullptr。
