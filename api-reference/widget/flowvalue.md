---
title: "FlowValue"
---

# FlowValue <Badge type="info" text="类" />

**头文件：** `#include <hiyui/widget/workflow/workflow_types.h>`

**命名空间：** `hiyui`

端口值，整数与浮点之间可互换读取，其余类型不符时返回零值

## 公开方法

### toInt32

```cpp
int32_t toInt32() const
```

读取 32 位整数；Int32 与 Double 可转换，其余返回 0。

### toDouble

```cpp
double toDouble() const
```

读取双精度浮点；Int32 与 Double 可转换，其余返回 0。

### toBool

```cpp
bool toBool() const
```

读取布尔，仅 Bool 类型返回其值，其余返回 false。

### toString

```cpp
const std::string & toString() const
```

读取字符串，仅 String 类型返回内容，其余返回空串。
