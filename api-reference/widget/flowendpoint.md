---
title: "FlowEndpoint"
---

# FlowEndpoint <Badge type="info" text="结构体" />

**头文件：** `#include <hiyui/widget/workflow/workflow_types.h>`

**命名空间：** `hiyui`

连线端点，指向容器的一个输入或输出端口

端点在 connect 调用时解析，之后包装器生命周期不再影响连线。

## 公开成员

### container

```cpp
FlowContainer * container
```

目标容器

### index

```cpp
uint16_t index
```

端口序号，从 0 开始

### output

```cpp
bool output
```

true 为输出端口
