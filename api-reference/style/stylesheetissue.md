---
title: "StyleSheetIssue"
---

# StyleSheetIssue <Badge type="info" text="结构体" />

**头文件：** `#include <hiyui/style/stylesheet.h>`

**命名空间：** `hiyui`

样式表解析或应用过程中的单条诊断

## 公开成员

### selector

```cpp
std::string selector
```

相关选择器，解析失败时为可识别片段

### property

```cpp
std::string property
```

相关属性名，选择器级诊断为空

### value

```cpp
std::string value
```

被拒绝的声明值，可为空
