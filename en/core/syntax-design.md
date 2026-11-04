---
title: Widget Syntax
---

# Widget Syntax

HIY-UI uses three syntaxes to build UI: `{}` sets initial properties, `()` places child widgets, `.method()` binds events and runtime changes.

```cpp
VBox({.padding = 12, .gap = 8})(
  Label({.text = "Account"}),
  Button({.text = "Save"}).onClick(save)
);
```

| Syntax | Purpose | Example |
| --- | --- | --- |
| `{}` | Initial properties | `Button({.text = "Save"})` |
| `()` | Child widgets | `VBox({})(title, content)` |
| `.method()` | Events, styles, runtime state | `.onClick(save)`、`.bg(0xB3261E)` |

## Props

Each widget has a Props struct; all fields have defaults. Only set fields you need, in declaration order.

```cpp
Button button({
  .text = "Save",
  .width = 120,
});
```

| Default Value | Meaning |
| --- | --- |
| `HIYUI_DEFAULT` | Color follows current theme |
| `HIYUI_AUTO` | Size calculated by content |

Complete definitions in [Constants and Sentinel Values](/en/core/constants).

## Child Widgets

Container widgets (`VBox`, `HBox`, `Card`, etc.) accept child widgets via `()`. Children mount together with the container.

```cpp
Card({.title = "Network"})(
  Label({.text = "Connected"}),
  Switch({.checked = true})
);
```

Named variables must be passed with `std::move`. Mount, move, and reference rules in [Container and Ref](/en/core/container-ref).

## Method Chaining

Chained methods return the widget itself, allowing continuous calls.

```cpp
Button({.text = "Delete"})
  .bg(0xB3261E)
  .enabled(canDelete)
  .onClick(removeItem);
```

Style, size, event, and reference methods can be called before mount; they take effect in call order.

## Override Order

When the same property is set multiple times, the last one wins. From lowest to highest priority:

1. `themeStyle(WidgetType)`: widget theme
2. `themeStyle(provider)`: default style function
3. Props fields
4. Chained methods and `style()`

Two additional rules:

- After setting default state background (`bg()` or `style()` background), `surface()` material no longer takes effect.
- After manually setting size or padding, `layoutRules()` no longer controls those properties; other properties respond normally. `clearLayoutRules()` does not restore these properties.

## Restore Defaults

| Method | Pass | Effect |
| --- | --- | --- |
| `bg()`、`textColor()`、`borderColor()` and other color methods | `HIYUI_DEFAULT` | Restore theme color |
| `fontSize()`、`radius()`、`padding()`、`margin()`、`opacity()`、`borderWidth()` and single-side padding/margin | `HIYUI_DEFAULT_INT` | Restore widget default |

## Related Pages

- [Widget](/en/core/widget)
- [Container and Ref](/en/core/container-ref)
- [Events](/en/core/event-system)
