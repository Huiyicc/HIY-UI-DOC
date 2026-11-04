---
title: "HtmlLoadOptions"
---

# HtmlLoadOptions <Badge type="info" text="Struct" />

**Header:** `#include <hiyui/html/html_layout.h>`

**Namespace:** `hiyui`

## Public Members

### maxBytes

```cpp
size_t maxBytes
```

输入 HTML 及单次变量展开的字节上限。

### maxNodes

```cpp
size_t maxNodes
```

节点数量上限，包含源元素、匿名文本和行内片段。

### maxDepth

```cpp
size_t maxDepth
```

元素、变量求值及 CSS 导入的深度上限，文档根深度为 0。

### maxResourceBytes

```cpp
size_t maxResourceBytes
```

CSS 与图片累计资源字节上限；像素按宽乘高乘 4 计数；样式表重复展开累计上限为本值加 maxBytes。

### maxImagePixels

```cpp
size_t maxImagePixels
```

页面累计解码像素上限；相同规范化地址只计一次。
