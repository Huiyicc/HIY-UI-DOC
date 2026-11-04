---
title: "RichText"
---

# RichText <Badge type="info" text="Class" />

**Header:** `#include <hiyui/widget/rich_text.h>`

**Namespace:** `hiyui`

展示分段文字和原子行内组件，所有操作在 UI 线程调用。

**Inherits:** `hiyui::Chainable< RichText >`

## Public Methods

### content

```cpp
RichText & content(const RichTextContent &value) &
```

复制并替换内容，旧片段引用失效；未继续使用且仍属于本组件的旧行内组件被销毁。 无效行内引用按空内容处理；保留空白模式下制表位间隔为八个空格。

| Name | Description |
|---|---|
| `std::invalid_argument` | 重复 ID 或组件、越界范围、无效样式、含 NUL 文本、互斥内容冲突或行内组件不属于本组件。 |
| `std::length_error` | 文本与行内对象总字节数超出 int 范围。 |

### formats

```cpp
bool formats(std::span< const RichTextStyle > styles)
```

替换各 run 的样式，保留片段身份；未挂载、已销毁或数量不匹配时返回 false 且不修改内容。

| Name | Description |
|---|---|
| `std::invalid_argument` | 样式字段超出有效范围。 |

### fragment

```cpp
RichTextFragment fragment(std::string_view id) const
```

按非空 ID 查询片段；不存在、未挂载或组件销毁后返回空引用。

### fragmentAt

```cpp
RichTextFragment fragmentAt(Point point) const
```

命中相对组件左上角的物理像素点，返回覆盖 run 最少的片段；等大范围使用后声明者，未命中返回空引用。

### onFragmentClick

```cpp
RichText & onFragmentClick(F &&handler, EventHandle *handle=nullptr) &
```

追加片段点击回调，参数为 const `RichTextFragment` &amp;；解绑和销毁沿用 `Widget` 事件契约。
