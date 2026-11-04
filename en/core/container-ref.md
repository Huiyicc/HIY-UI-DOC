---
title: Container and Ref
---

# Container and Ref

Containers use `()` to mount child widgets. `Ref<T>` is a non-owning reference to a mounted widget; after the C++ variable leaves scope, you can still access the widget through it.

```cpp
Label status({.text = "Idle"});
auto statusRef = status.ref();

VBox({.gap = 8})(
  std::move(status),
  Button({.text = "Run"}).onClick([statusRef] {
    statusRef.with([](Label &label) { label.textContent("Running"); });
  })
).init(parent);
```

## Mount

| Syntax | Behavior |
| --- | --- |
| `container(children...)` | Assemble first, mount later; container mounts with children attached; parent manages them afterwards |
| `container(std::move(child))` | Named variables must use `std::move`; original variable becomes empty, but associated `Ref` still points to the widget |
| Moving a mounted widget into another mounted container | Widget moves to new container; position preserved under same parent |

Assemble the tree first, then mount once:

```cpp
auto form = VBox({.padding = 16, .gap = 8})(
  Label({.text = "Name"}),
  Input({.placeholder = "Display name"}),
  Button({.text = "Save"})
);
form.init(parent);
```

## Ref

| Method | Returns | Description |
| --- | --- | --- |
| `widget.ref()` | `Ref<T>` | Get reference; can call before mount |
| `widget.ref(out)` | widget itself | Write into existing `Ref` variable; enables chaining |
| `Ref<T>(widget)` | — | Create reference from widget |
| `bind(widget)` | `void` | Change to point to another widget; doesn't affect copied refs |
| `reset()` | `void` | Clear reference; doesn't delete widget |
| `operator bool()` | `bool` | `true` if mounted and not destroyed |
| `operator->()` | — | Call widget methods; invalid refs cannot use this |
| `with(callback)` | `bool` | Call `callback(T &)` if valid, return `true`; otherwise `false` |
| `destroy()` | `void` | Delete widget and children; no-op on empty or repeated calls |
| `raw()` | `lv_obj_t *` | Underlying object; `nullptr` if invalid |

## Rules

- **Refs don't own widgets**: copying `Ref` only adds a pointer; doesn't extend widget lifetime.
- **Invalid immediately after destroy**: widget or ancestor deletion invalidates `Ref` right away; never points to a different widget at the same address.
- **Check before use**: widget may be destroyed. Use `with()` or check `if (ref)` before `->`.
- **`with()` parameter valid only in callback**: don't save its pointer or reference.
- **Capture after establishing**: lambda captures `Ref` copy. Capturing empty `Ref` then assigning original won't update the copy.
- **UI thread only**.
- **Don't store business data in widget**: `Ref` is only for widget access. Application owns selection state, drafts, etc.

## Related Pages

- [Widget Syntax](/en/core/syntax-design)
- [Events](/en/core/event-system)
- [Cross-Platform Tasks & Layout](/en/guide/cross-platform)
