---
title: "StyleSheetIssue"
---

# StyleSheetIssue <Badge type="info" text="Struct" />

**Header:** `#include <hiyui/style/stylesheet.h>`

**Namespace:** `hiyui`

Single diagnostic while parsing or applying a stylesheet

## Public Members

### selector

```cpp
std::string selector
```

Related selector, identifiable fragment when parsing fails

### property

```cpp
std::string property
```

Related property name, empty for selector-level issues

### value

```cpp
std::string value
```

Rejected declaration value, may be empty
