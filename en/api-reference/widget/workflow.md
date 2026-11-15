---
title: "Workflow"
---

# Workflow <Badge type="info" text="Class" />

**Header:** `#include <hiyui/widget/workflow/workflow.h>`

**Namespace:** `hiyui`

Workflow model and executor holding containers, wires and the start order

Owned exclusively by WorkflowCanvas, or constructed standalone for headless execution. All methods must be called on the UI thread. run advances one container per step through the event loop; start containers fire their start event once each in addStart order, then execute events follow the wire topology, queueing only after all wired inputs have arrived. Each container executes at most once per run, and run refuses to start when the wires contain a cycle.

## Public Methods

### connect

```cpp
bool connect(FlowEndpoint from, FlowEndpoint to)
```

Creates a wire from an output port to an input port

Succeeds when the types match, the input port is free and the two ends belong to different containers; from must be an output endpoint and to an input endpoint.

### disconnect

```cpp
bool disconnect(FlowEndpoint from, FlowEndpoint to)
```

Removes a wire; the endpoints must match the connect call.

### connected

```cpp
bool connected(FlowEndpoint from, FlowEndpoint to) const
```

Whether the two endpoints are already wired.

### addStart

```cpp
Workflow & addStart(FlowContainer &container)
```

Appends a start container; duplicates are ignored

The container must already be mounted on a canvas.

### run

```cpp
bool run()
```

Starts a stepping run

true when started; false with the state unchanged when there is no start container or the wires contain a cycle.

### cancel

```cpp
void cancel()
```

Cancels the run; queued containers return to Idle.

### failureReason

```cpp
const char * failureReason() const
```

Reason of the latest failure, or nullptr when none.

### onRunEvent

```cpp
Workflow & onRunEvent(F &&handler) &
```

Binds a run event callback; repeated binds are appended

Callable with signature void(const FlowRunEvent&amp;)
