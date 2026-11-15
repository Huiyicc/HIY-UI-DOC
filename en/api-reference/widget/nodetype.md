---
title: "NodeType"
---

# NodeType <Badge type="info" text="Class" />

**Header:** `#include <hiyui/widget/workflow/workflow_types.h>`

**Namespace:** `hiyui`

Node type handle used for container inputs and outputs; only equal types can be wired

Types are registered through registerNodeType; the registry is shared process-wide.

## Public Methods

### name

```cpp
const char * name() const
```

Type name; an empty handle returns nullptr.

### color

```cpp
uint32_t color() const
```

Type color in 0xRRGGBB; 0 for an empty handle.

### valid

```cpp
bool valid() const
```

Whether this is a registered type.

## Friends

### registerNodeType

Registers a node type; registering an existing name returns the existing handle and ignores the new color

Type name; nullptr or an empty string returns an empty handle Port and wire color in 0xRRGGBB

### findNodeType

Finds a node type by name; an empty handle when not found.
