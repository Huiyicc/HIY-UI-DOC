---
title: "WorkflowCanvasProps"
---

# WorkflowCanvasProps <Badge type="info" text="结构体" />

**头文件：** `#include <hiyui/widget/workflow/workflow_canvas.h>`

**命名空间：** `hiyui`

工作流画布的静态配置

世界尺寸为主题逻辑像素。

## 公开成员

### worldWidth

```cpp
int worldWidth
```

世界层宽度

### worldHeight

```cpp
int worldHeight
```

世界层高度

### bg

```cpp
uint32_t bg
```

画布背景色，HIYUI_DEFAULT 跟随主题

### grid

```cpp
bool grid
```

是否绘制点阵网格

### minZoom

```cpp
float minZoom
```

最小缩放倍率

### maxZoom

```cpp
float maxZoom
```

最大缩放倍率
