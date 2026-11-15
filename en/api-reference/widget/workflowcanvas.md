---
title: "WorkflowCanvas"
---

# WorkflowCanvas <Badge type="info" text="Class" />

**Header:** `#include <hiyui/widget/workflow/workflow_canvas.h>`

**Namespace:** `hiyui`

Workflow canvas hosting containers, wires and viewport interaction

Drag empty space to pan and use the wheel to zoom (desktop builds); drag a port onto a port of the same type to wire, and delete the selected container or wire with deleteSelected. The canvas requires an explicit size or fill.

**Inherits:** `hiyui::Chainable< WorkflowCanvas >`

## Public Methods

### workflow

```cpp
Workflow & workflow()
```

The workflow model owned by this canvas.

### zoom

```cpp
float zoom() const
```

Current zoom factor, or 1 when unmounted.

### zoomTo

```cpp
WorkflowCanvas & zoomTo(float factor, Point screenCenter) &
```

Zooms to a factor keeping screenCenter fixed

Target factor, clamped to the Props minZoom and maxZoom Fixed point in canvas-local physical pixels

### fitView

```cpp
WorkflowCanvas & fitView() &
```

Zooms to fit and centers all containers, capped at 1.

### connect

```cpp
bool connect(FlowEndpoint from, FlowEndpoint to)
```

Creates a wire with the same semantics as Workflow::connect.

### disconnect

```cpp
bool disconnect(FlowEndpoint from, FlowEndpoint to)
```

Removes a wire with the same semantics as Workflow::disconnect.

### deleteSelected

```cpp
WorkflowCanvas & deleteSelected() &
```

Deletes the selected container or wire; no action when nothing is selected.
