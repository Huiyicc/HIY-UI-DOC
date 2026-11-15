---
title: "NodeType"
---

# NodeType <Badge type="info" text="类" />

**头文件：** `#include <hiyui/widget/workflow/workflow_types.h>`

**命名空间：** `hiyui`

节点类型句柄，用于容器的入口和出口，相同类型才能连线

类型经 registerNodeType 注册，注册表进程级共享。

## 公开方法

### name

```cpp
const char * name() const
```

类型名称，空句柄返回空指针。

### color

```cpp
uint32_t color() const
```

类型颜色 0xRRGGBB，空句柄返回 0。

### valid

```cpp
bool valid() const
```

是否为已注册类型。

## 友元

### registerNodeType

注册节点类型，同名重复注册返回既有句柄并忽略新颜色

| 参数 | 说明 |
|---|---|
| `name` | 类型名称，nullptr 或空串返回空句柄 |
| `color` | 端口与连线颜色 0xRRGGBB |

### findNodeType

按名称查找节点类型，未找到返回空句柄。
