---
title: "RichTextFragment"
---

# RichTextFragment <Badge type="info" text="Class" />

**Header:** `#include <hiyui/widget/rich_text.h>`

**Namespace:** `hiyui`

非拥有片段引用；内容替换及组件销毁后失效，样式和环境变化不使其失效。

## Public Methods

### href

```cpp
std::string href() const
```

返回本片段或包含它的最小范围的链接目标；等大范围使用后声明者，失效时返回空字符串。

### text

```cpp
std::string text() const
```

返回片段纯文本，不包含行内组件的文字；失效引用返回空字符串。

### bounds

```cpp
std::vector< Rect > bounds() const
```

返回相对组件左上角的物理像素矩形；跨行片段包含多个矩形，失效引用返回空数组。
