---
title: "StyleSheetResult"
---

# StyleSheetResult <Badge type="info" text="Struct" />

**Header:** `#include <hiyui/style/stylesheet.h>`

**Namespace:** `hiyui`

Result of setStyleSheet

Issues are ordered by discovery, error-level diagnostics mean the related rule or declaration was not applied.

## Public Methods

### hasErrors

```cpp
bool hasErrors() const
```

Returns true when error-level issues exist.

### operator bool

```cpp
operator bool() const
```

Returns true when no error-level issues exist.
