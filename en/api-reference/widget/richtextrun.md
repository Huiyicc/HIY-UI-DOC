---
title: "RichTextRun"
---

# RichTextRun <Badge type="info" text="Struct" />

**Header:** `#include <hiyui/widget/rich_text.h>`

**Namespace:** `hiyui`

## Public Members

### widget

```cpp
Ref< Widget > widget
```

原子行内组件，必须保持为直接子组件；移出后停止排版，与 text、lineBreak 互斥。

### lineBreak

```cpp
bool lineBreak
```

强制换行，不受 whiteSpace 影响。
