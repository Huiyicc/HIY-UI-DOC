---
title: "BgFill"
---

# BgFill <Badge type="info" text="结构体" />

**头文件：** `#include <hiyui/style/style.h>`

**命名空间：** `hiyui`

背景填充

## 公开成员

### color

```cpp
RGBA color
```

填充色，透明度由 `RGBA` alpha 控制

### gradient

```cpp
Gradient gradient
```

渐变配置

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
