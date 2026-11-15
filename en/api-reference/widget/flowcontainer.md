---
title: "FlowContainer"
---

# FlowContainer <Badge type="info" text="Class" />

**Header:** `#include <hiyui/widget/workflow/flow_container.h>`

**Namespace:** `hiyui`

Data-flow stage container mounted on a WorkflowCanvas

Inputs and outputs bind NodeTypes, and only ports of equal type can be wired. Child components mount into the middle of the body through operator() and can bind data with State. onStart fires once per run for start containers, and onExecute fires after all wired inputs have arrived. init requires an already-initialized canvas; input and output must be called before init.

**Inherits:** `hiyui::Container< FlowContainer >`

## Public Methods

### input

```cpp
FlowContainer & input(const char *name, NodeType type) &
```

Appends an input port bound to a node type; must be called before init

Calls after init do nothing. The name is copied.

### output

```cpp
FlowContainer & output(const char *name, NodeType type) &
```

Appends an output port bound to a node type; must be called before init.

### onStart

```cpp
FlowContainer & onStart(F &&handler, EventHandle *handle=nullptr) &
```

Binds the start event, fired once per run only for containers registered with addStart

Callable with signature void(FlowCtx&amp;)

### onExecute

```cpp
FlowContainer & onExecute(F &&handler, EventHandle *handle=nullptr) &
```

Binds the execute event, fired after all wired inputs have arrived.

### status

```cpp
FlowStatus status() const
```

Current run status; Idle when unmounted.

### collapse

```cpp
FlowContainer & collapse(bool value) &
```

Collapses or expands the body; when collapsed, wire endpoints land on the header edges.

### move

```cpp
FlowContainer & move(int x, int y) &
```

Moves to a canvas world coordinate in theme logical pixels.
