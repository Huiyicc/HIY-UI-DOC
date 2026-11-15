---
title: "FlowValue"
---

# FlowValue <Badge type="info" text="Class" />

**Header:** `#include <hiyui/widget/workflow/workflow_types.h>`

**Namespace:** `hiyui`

Port value; integers and floats are interchangeable when read, other type mismatches return zero values

## Public Methods

### toInt32

```cpp
int32_t toInt32() const
```

Reads a 32-bit integer; Int32 and Double convert, others return 0.

### toDouble

```cpp
double toDouble() const
```

Reads a double; Int32 and Double convert, others return 0.

### toBool

```cpp
bool toBool() const
```

Reads a boolean; only Bool returns its value, others return false.

### toString

```cpp
const std::string & toString() const
```

Reads the string; only String returns content, others return an empty string.
