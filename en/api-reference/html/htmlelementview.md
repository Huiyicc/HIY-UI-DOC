---
title: "HtmlElementView"
---

# HtmlElementView <Badge type="info" text="Struct" />

**Header:** `#include <hiyui/html/html_profile.h>`

**Namespace:** `hiyui`

工厂调用期间有效的元素内容，字符串和属性均为借用。

## Public Methods

### attribute

```cpp
std::string_view attribute(std::string_view name) const
```

**Returns:** 属性不存在时返回空视图；名称按 HTML 的小写形式查询。
