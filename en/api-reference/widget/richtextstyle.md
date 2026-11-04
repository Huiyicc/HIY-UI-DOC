---
title: "RichTextStyle"
---

# RichTextStyle <Badge type="info" text="Struct" />

**Header:** `#include <hiyui/widget/rich_text.h>`

**Namespace:** `hiyui`

## Public Members

### lineHeight

```cpp
float lineHeight
```

最小行高，逻辑像素，范围 0–1000000；0 使用字体高度。

### hidden

```cpp
bool hidden
```

隐藏本 run，行内组件的可见性同时更新。

### margin

```cpp
BoxEdges margin
```

行内组件的外边距，百分比相对可用行宽；文字 run 不使用。

### baselineOffset

```cpp
float baselineOffset
```

行内组件基线偏移，逻辑像素，正值上移。
