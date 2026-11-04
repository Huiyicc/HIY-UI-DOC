---
title: "HtmlTagMapping"
---

# HtmlTagMapping <Badge type="info" text="Struct" />

**Header:** `#include <hiyui/html/html_profile.h>`

**Namespace:** `hiyui`

## Public Members

### context

```cpp
std::shared_ptr< void > context
```

加载实例共享持有的工厂上下文，根组件清理后释放；不得反向拥有布局实例。
