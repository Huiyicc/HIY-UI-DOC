---
title: "WorkflowCanvas"
---

# WorkflowCanvas <Badge type="info" text="类" />

**头文件：** `#include <hiyui/widget/workflow/workflow_canvas.h>`

**命名空间：** `hiyui`

工作流画布，承载容器、连线与视口交互

拖动空白平移，滚轮缩放（桌面构建），拖动端口到类型相同的端口建线， 点选容器或连线后用 deleteSelected 删除。画布需要显式尺寸或 fill。

**继承自：** `hiyui::Chainable< WorkflowCanvas >`

## 公开方法

### workflow

```cpp
Workflow & workflow()
```

画布持有的工作流模型。

### zoom

```cpp
float zoom() const
```

当前缩放倍率，未挂载返回 1。

### zoomTo

```cpp
WorkflowCanvas & zoomTo(float factor, Point screenCenter) &
```

缩放到指定倍率，以 screenCenter 为不动点

| 参数 | 说明 |
|---|---|
| `factor` | 目标倍率，截断到 Props 的 minZoom 与 maxZoom |
| `screenCenter` | 不动点，画布局部物理像素坐标 |

### fitView

```cpp
WorkflowCanvas & fitView() &
```

缩放并居中全部容器，倍率不超过 1。

### connect

```cpp
bool connect(FlowEndpoint from, FlowEndpoint to)
```

建立连线，语义与 `Workflow::connect` 一致。

### disconnect

```cpp
bool disconnect(FlowEndpoint from, FlowEndpoint to)
```

移除连线，语义与 `Workflow::disconnect` 一致。

### deleteSelected

```cpp
WorkflowCanvas & deleteSelected() &
```

删除当前选中的容器或连线，无选中时无操作。
