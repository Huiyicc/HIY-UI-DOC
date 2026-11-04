---
title: "StyleOverride"
---

# StyleOverride <Badge type="info" text="Class" />

**Header:** `#include <hiyui/style/style_override.h>`

**Namespace:** `hiyui`

拥有一层可替换的普通状态样式覆盖，析构时恢复下层样式。 多层按创建顺序覆盖 Widget::style；set 不改变层顺序。 不持有组件所有权；组件销毁后操作无效，所有操作须在 UI 线程执行。

## Public Methods

### StyleOverride

```cpp
StyleOverride(Widget &target, const Style &style=Style{})
```

绑定已初始化组件；未初始化时创建空句柄。

### set

```cpp
void set(const Style &style)
```

替换本层全部字段；未设置及 DEFAULT 字段使用下层值。 文件和符号图片源复制字符串，像素图片源在本层有效期间须保持存活。

### reset

```cpp
void reset()
```

移除本层并解除绑定；空句柄及重复调用无操作。
