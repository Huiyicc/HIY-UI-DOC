---
title: "HtmlTagMapping"
---

# HtmlTagMapping <Badge type="info" text="结构体" />

**头文件：** `#include <hiyui/html/html_profile.h>`

**命名空间：** `hiyui`

## 公开成员

### context

```cpp
std::shared_ptr< void > context
```

加载实例共享持有的工厂上下文，根组件清理后释放；不得反向拥有布局实例。
