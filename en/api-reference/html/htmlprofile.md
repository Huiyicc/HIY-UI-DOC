---
title: "HtmlProfile"
---

# HtmlProfile <Badge type="info" text="Struct" />

**Header:** `#include <hiyui/html/html_profile.h>`

**Namespace:** `hiyui`

一次加载使用的标签映射和默认 CSS，加载时复制描述。 标签按 ASCII 小写匹配，覆盖同名内置标签；重复标签或空工厂产生 InvalidInput。 默认 CSS 不接受 !important，文档 CSS 可覆盖它；配置不影响其他实例。
