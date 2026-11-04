---
title: "BgFill"
---

# BgFill <Badge type="info" text="Struct" />

**Header:** `#include <hiyui/style/style.h>`

**Namespace:** `hiyui`

Background fill

## Public Members

### color

```cpp
RGBA color
```

Fill color, opacity controlled by RGBA alpha

### gradient

```cpp
Gradient gradient
```

Gradient configuration

### layers

```cpp
Gradient layers
```

由前到后的渐变层；每层的透明度与底色合成。

### layerCount

```cpp
int layerCount
```

-1 不覆盖，0 清除，1–4 指定层数；使用层时忽略 gradient，支持至多 4194304 个物理像素。
