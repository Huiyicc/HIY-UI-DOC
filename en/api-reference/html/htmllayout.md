---
title: "HtmlLayout"
---

# HtmlLayout <Badge type="info" text="Class" />

**Header:** `#include <hiyui/html/html_layout.h>`

**Namespace:** `hiyui`

从 HTML 创建组件树，加载结果观察已挂载组件。 所有操作在 UI 线程调用；销毁结果不销毁组件，挂载根销毁时释放运行期资源。 支持 style 属性、style 标签、文本、盒模型、Flex 换行伸缩对齐、尺寸上下限和溢出控制。 不支持的语义按 policy 产生诊断；链接仅提供点击事件，不执行导航或脚本。

## Public Methods

### get

```cpp
Ref< Widget > get(std::string_view id) const
```

按文档内 ID 获取组件；不存在或已销毁时返回空引用。

### fragment

```cpp
RichTextFragment fragment(std::string_view id) const
```

获取混合正文中的 ID 片段；不属于独立组件，失效规则沿用 RichTextFragment。

### root

```cpp
Ref< Widget > root() const
```

获取挂载根组件；空结果、加载失败或已销毁时返回空引用。

### diagnostics

```cpp
const std::vector< HtmlDiagnostic > & diagnostics() const
```

返回当前加载或更新诊断；借用至下一次查询或结果销毁。

### hasErrors

```cpp
bool hasErrors() const
```

当前诊断中包含错误时返回 true。

### operator bool

```cpp
operator bool() const
```

根组件仍有效且当前没有错误诊断时返回 true。

## Static Methods

### fromString

```cpp
static HtmlLayout fromString(Widget &parent, std::string_view html, HtmlLoadOptions options={})
```

同步解析并挂载，复制输入；错误时回滚本次创建并保留诊断。

### fromString

```cpp
static HtmlLayout fromString(Widget &parent, std::string_view html, HtmlLoadOptions options, const HtmlProfile &profile)
```

使用指定映射加载，复制 HTML、标签描述与默认 CSS，共享持有工厂上下文至根清理。

### fromString

```cpp
static HtmlLayout fromString(Widget &parent, std::string_view html, HtmlLoadOptions options, const HtmlProfile &profile, const HtmlResources &resources)
```

使用实例资源配置加载；复制配置并缓存图片及样式表快照，主题和宽度变化不重新加载资源。 资源错误时回滚；提供者上下文共享持有至根清理。
