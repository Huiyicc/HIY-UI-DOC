---
title: Resources, Data Binding and Commands
---

# Resources, Data Binding and Commands

`XmlContext` stores strings, styles, runtime data, list data, and event handlers used by XML UI. Copying `XmlContext` shares the same data; after reloading the layout you can continue to use it.

```cpp
XmlContext context;
context.setResource("title", "Playlist");
context.setBinding("volume", "50");
context.registerCommand("openSong", openSong, &state);
```

```xml
<VBox xmlns="urn:hiyui:ui">
  <Label text="{resource:title}"/>
  <Slider value="{binding:volume}" twoWay="value"/>
  <Button text="Open" onClick="openSong" commandParameter="track-01"/>
</VBox>
```

## Expressions

| Expression | Available Location | Value |
|---|---|---|
| `{resource:name}` | Ordinary attributes | String from resource, read once at creation |
| `{binding:name}` | Bindable attributes, `commandParameter` | Runtime data, auto-update on change |
| `{i18n:id\|source}` | Bindable string attributes | Translation for current language |
| `{collection:name}` | `Repeater.items` | List data |
| `{item:field}` | Inside `ItemTemplate` | Current list item field |
| `{item:index}` | Inside `ItemTemplate` | Current item index, 0-based |

Multiple expressions can be mixed in string attributes:

```xml
<Label text="{resource:title} · Total {binding:count} items"/>
```

Rules:

- Non-string attributes accept only one complete expression: `value="{binding:volume}"` works, `value="1{binding:volume}"` does not.
- Use `{{` and `}}` for literal braces.
- Missing resource: error `UnknownResource`. Missing binding: warning `UnknownBinding`; then `setBinding` takes effect.

## Resources

Resources are written inside a component as direct child elements and must have a non-empty `id`:

```xml
<VBox xmlns="urn:hiyui:ui" gap="8">
  <String id="title" value="Playlist"/>
  <Style id="section" bg="Surface" radius="8" padH="12" padV="8">
    <State name="Hovered" bg="SurfaceVariant"/>
  </Style>

  <Label text="{resource:title}"/>
  <HBox style="section"><Label text="Content"/></HBox>
</VBox>
```

| Element | Purpose |
|---|---|
| `String` | Text; `value` is content |
| `Style` | Named style; widget references with `style="id"` |
| `ContextMenu` | Context menu; see [Menu Resources](#menu-resources) |

Lookup rules:

- Resources are visible to all descendants of the component they belong to, regardless of declaration order.
- Inner resources with the same name override outer ones.
- When not found in XML, lookup proceeds to resources registered in `XmlContext`.
- Resource `id` must be unique at the same level, even across different types.

Register global resources in C++:

```cpp
context.setResource("title", "Settings");
context.setStyle("section", {.normal = {.radius = 8, .padH = 12, .padV = 8}});
```

### Style Attributes

| Attribute | Values |
|---|---|
| `bg`, `color`, `borderColor`, `shadowColor`, `gradientFrom`, `gradientTo`, `backdropTint` | Color or theme role |
| `fontSize` | Integer greater than 0 |
| `radius`, `padH`, `padV`, `marginH`, `marginV`, `borderWidth`, `shadowBlur` | Integer >= 0 |
| `shadowOffsetX`, `shadowOffsetY` | Integer |
| `lineHeight` | `0.5`–`4` |
| `opacity`, `shadowOpacity`, `gradientFromOpacity`, `gradientToOpacity`, `gradientMainStop`, `gradientGradStop`, `backdropOpacity`, `backdropTintOpacity` | `0`–`255` |
| `backdropBlurRadius` | `0`–`254` |
| `shadowTop`, `shadowRight`, `shadowBottom`, `shadowLeft` | Boolean; shadow on all sides by default; if any one is set, unset sides are `false` |
| `shadowPlacement` | `Outer` or `Inset` |
| `gradientDir` | `None`, `Vertical`, `Horizontal` |
| `transition` | Duration in milliseconds |

`State` child elements set styles for other states; `name` is one of `Hovered`, `Pressed`, `Focused`, `Checked`, or `Disabled`. `State` does not support attributes starting with `backdrop`.

Notes:

- Colors using theme roles auto-update on theme change.
- Size attributes auto-update on DPI change.
- Fields modified after loading via `bg()`, `style()` etc. retain their modified values across theme changes.
- If `Style` has no `transition`, the widget's existing transition animation is cleared. When theme animation is disabled, transitions complete immediately.

## Runtime Data

```cpp
context.setBinding("volume", "50");
context.setBinding("count", "3");
```

```xml
<Slider value="{binding:volume}"/>
<Label text="Volume {binding:volume}, {binding:count} items"/>
```

All widgets support binding `hidden`, `enabled`, `scrollable`, `opacity`, `flex`. Other attributes depend on widget registration.

| Method | Returns | Description |
|---|---|---|
| `setBinding(name, value)` | `bool` | Set value and update all bound widgets |
| `updateBinding(name, value)` | `XmlBindingUpdateResult` | Same as above, return detailed result |
| `lastBindingUpdateResult()` | `XmlBindingUpdateResult` | Result of most recent update |

Update execution:

1. Check all bound widgets can accept the new value; if any widget rejects it, no changes are made.
2. After checks pass, apply to each widget. If a widget fails, result is `ApplyFailed`; already-updated widgets are not reverted.
3. `targetCount` is the number of widgets participating in the update; `updatedCount` is the number successfully updated.

If `setBinding` is called again during an update, calls are queued in order. Bindings are automatically removed when a widget is destroyed.

### Two-Way Binding

`twoWay` specifies the attribute name to write back; when the user operates the widget, the new value is written back to the binding:

```xml
<Slider value="{binding:volume}" twoWay="value"/>
```

Rules:

- Target attribute must be a single complete `{binding:...}` expression; the widget must support reading that attribute's value.
- If the new value is rejected by other bound widgets, the binding keeps the old value and the widget displays the old value again.

## Internationalization

```xml
<Label text="{i18n:app.title|Settings}"/>
<Input placeholder="{i18n:app.search|Search}"/>
```

After calling `setLocale()` text automatically updates.

Rules:

- Expression must be the entire attribute value; cannot be mixed with other text or expressions.
- Parameters and plurals not supported; use C++ binding for complex text.
- Cannot be used for `twoWay`.

Add XML files or directories to `target_link_i18n(app SOURCES ...)` to auto-extract strings during build. See [Internationalization](/en/core/i18n).

## List Data

```cpp
const XmlCollectionField first[] = {{"id", "track-01"}, {"title", "Night Drive"}};
const XmlCollectionField second[] = {{"id", "track-02"}, {"title", "After Rain"}};
const XmlCollectionItem songs[] = {{first, std::size(first)}, {second, std::size(second)}};

context.setCollection("playlist", songs);
```

```xml
<Repeater xmlns="urn:hiyui:ui" items="{collection:playlist}" gap="8" fill="width">
  <ItemTemplate>
    <Button text="{item:index}. {item:title}" commandParameter="{item:id}" onClick="openSong"/>
  </ItemTemplate>
</Repeater>
```

`Repeater` layout properties are the same as `VBox`. Only one root widget allowed inside `ItemTemplate`.

| Method | Description |
|---|---|
| `setCollection(name, items)` | Replace all data |
| `appendCollectionItem` | Append at end |
| `insertCollectionItem` | Insert at position |
| `replaceCollectionItem` | Replace at position |
| `removeCollectionItem` | Remove at position |
| `clearCollection` | Clear; create empty list if not exists |

Rules:

- Field names cannot be empty, cannot duplicate, and cannot be named `index`.
- Widgets in template cannot have `id`, cannot nest `Repeater`.
- `Repeater` can declare resources before `ItemTemplate`; all items can use them.
- Unregistered collection data: `Repeater` displays as empty with warning `UnknownBinding`.
- Update: first generate new content; if any `Repeater` fails, data and UI remain unchanged. `itemCount` is items after successful update; `updatedRepeaterCount` is updated `Repeater` count.

## Commands

`onClick`, `onPress`, `onLongPress`, `onChange` values are command names:

```cpp
void openSong(const XmlCommandEvent &event, void *userData) {
  auto *state = static_cast<PlayerState *>(userData);
  if (event.value.kind == XmlValueKind::String)
    state->open(event.value.string);
}

XmlContextRegistration command = context.registerCommand("openSong", openSong, &state);
```

| `event.value` | Condition |
|---|---|
| `String` | `commandParameter` is set |
| Widget current value | No `commandParameter`; widget supports value read |
| `None` | Other cases |

`commandParameter` can contain expressions; `{binding:...}` is read when the event fires.

Missing command: warning `UnknownHandler`; registering a command with the same name takes effect. After unregistration it is no longer called.

## Menu Resources

Available on SDL backend only. `ContextMenu` is a resource; widgets reference via `contextMenu` attribute:

```xml
<VBox xmlns="urn:hiyui:ui">
  <ContextMenu id="fileMenu" mode="Window">
    <Item text="Open" shortcut="Ctrl+O" onClick="onOpen"/>
    <Item separator="true"/>
    <Item text="Exit" disabled="true"/>
  </ContextMenu>

  <MenuBar><Item text="File" contextMenu="fileMenu"/></MenuBar>
  <Box contextMenu="fileMenu"/>
</VBox>
```

| `Item` Attribute | Description |
|---|---|
| `text` | Text |
| `shortcut` | Shortcut hint |
| `iconCodepoint` | Icon |
| `separator` | Separator line |
| `disabled` | Disabled |
| `onClick` | Command name |

`Item` can nest to form submenus. `mode` is `Inline` or `Window`. Menus registered in C++ via `registerMenuResource` can also be referenced by name.

## Related Pages

- [XML Layout Quick Start](/en/xml/quick-start)
- [Custom XML Widgets](/en/xml/custom-widget)
- [Internationalization](/en/core/i18n)
