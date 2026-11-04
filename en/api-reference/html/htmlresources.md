---
title: "HtmlResources"
---

# HtmlResources <Badge type="info" text="Struct" />

**Header:** `#include <hiyui/html/html_resource.h>`

**Namespace:** `hiyui`

一次 HTML 加载的资源配置，加载时复制，共享持有 context 至挂载根清理。

## Public Members

### baseUrl

```cpp
std::string baseUrl
```

相对地址的绝对基准目录，使用路径或 URI，以 / 结尾；为空时只接受绝对地址。

### image

```cpp
HtmlImageProvider image
```

为空时通过 PAL 读取本地绝对路径；网络及其他 URI 由提供者处理。

### stylesheet

```cpp
HtmlStylesheetProvider stylesheet
```

为空时通过 PAL 读取本地绝对文件；返回文本须不含 NUL。
