---
title: "WorkflowCanvasProps"
---

# WorkflowCanvasProps <Badge type="info" text="Struct" />

**Header:** `#include <hiyui/widget/workflow/workflow_canvas.h>`

**Namespace:** `hiyui`

Static configuration of a workflow canvas

World sizes are theme logical pixels.

## Public Members

### worldWidth

```cpp
int worldWidth
```

World layer width

### worldHeight

```cpp
int worldHeight
```

World layer height

### bg

```cpp
uint32_t bg
```

Canvas background; HIYUI_DEFAULT follows the theme

### grid

```cpp
bool grid
```

Whether to draw the dot grid

### minZoom

```cpp
float minZoom
```

Minimum zoom factor

### maxZoom

```cpp
float maxZoom
```

Maximum zoom factor
