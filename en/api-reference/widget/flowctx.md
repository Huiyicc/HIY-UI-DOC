---
title: "FlowCtx"
---

# FlowCtx <Badge type="info" text="Class" />

**Header:** `#include <hiyui/widget/workflow/workflow.h>`

**Namespace:** `hiyui`

Container event context, valid only while the event dispatches synchronously

Constructed by the executor when dispatching onStart and onExecute.

## Public Methods

### input

```cpp
FlowValue input(int index) const
```

Reads the input value arrived in this run; negative, out-of-range or not-yet-arrived ports return None.

### input

```cpp
FlowValue input(const char *name) const
```

Reads an input by port name; duplicates resolve to the first, None when not found.

### setOutput

```cpp
void setOutput(int index, FlowValue value)
```

Writes an output value propagated along wires after the event returns; negative or out-of-range indexes do nothing.

### fail

```cpp
void fail(const char *reason)
```

Marks a failure and aborts the run.

### container

```cpp
FlowContainer container() const
```

Temporary wrapper of the current container, valid within the full expression only.

### failureReason

```cpp
const char * failureReason() const
```

Failure reason, or nullptr when no failure was marked.
