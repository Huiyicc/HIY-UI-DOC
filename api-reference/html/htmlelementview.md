---
title: "HtmlElementView"
---

# HtmlElementView <Badge type="info" text="结构体" />

**头文件：** `#include <hiyui/html/html_profile.h>`

**命名空间：** `hiyui`

工厂调用期间有效的元素内容，字符串和属性均为借用。

## 公开方法

### attribute

```cpp
std::string_view attribute(std::string_view name) const
```

**返回值：** 属性不存在时返回空视图；名称按 HTML 的小写形式查询。
