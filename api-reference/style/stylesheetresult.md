---
title: "StyleSheetResult"
---

# StyleSheetResult <Badge type="info" text="结构体" />

**头文件：** `#include <hiyui/style/stylesheet.h>`

**命名空间：** `hiyui`

setStyleSheet 的返回结果

issues 按发现顺序排列，错误级别的诊断表示对应规则或声明未生效。

## 公开方法

### hasErrors

```cpp
bool hasErrors() const
```

存在错误级别诊断时返回 true。

### operator bool

```cpp
operator bool() const
```

不存在错误级别诊断时返回 true。
