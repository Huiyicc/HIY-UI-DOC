---
title: XML Layout Quick Start
---

# XML Layout Quick Start

Describe UI in XML and load it at runtime to build a widget tree. Ideal for separating UI from code and supporting hot reload.

```xml
<!-- ui/panel.xml -->
<VBox xmlns="urn:hiyui:ui" padding="16" gap="8">
  <Label id="title" text="{resource:title}"/>
  <Button text="Close" onClick="onClose"/>
</VBox>
```

```cpp
XmlContext context;
context.setResource("title", "Settings");
context.registerCommand("onClose", onClose, userData);

XmlLayout layout = XmlLayout::fromFile(parent, "ui/panel.xml", context);
Ref<Label> title = layout.get<Label>("title");
```

Build option `HIYUI_ENABLE_XML_LAYOUT` defaults to `ON`. Loading completes synchronously on the UI thread.

Built-in widgets use namespace `urn:hiyui:ui`, typically declared as the default `xmlns` on the root element. Prefixes are local aliases within the current file; widget lookup uses the namespace URI and tag name.

## Loading

| Method | Input |
|---|---|
| `XmlLayout::fromFile(parent, path, context, options)` | File path |
| `XmlLayout::fromString(parent, xml, context, options)` | String |
| `XmlLayout::fromReader(parent, reader, userData, context, options)` | Read callback |

`parent` can be `Widget &` or `Ref<T>`. `context` and `options` are optional.

`XmlLayout` queries the tree but does not own it. Destroying it does not delete widgets. After a widget or its parent is destroyed, `get()` returns an empty reference. After the root is destroyed, converting `layout` to `bool` returns `false`.

| Method | Returns | Description |
|---|---|---|
| `get<T>(id)` | `Ref<T>` | Get widget by `id`; returns empty if missing, destroyed, or type mismatch |
| `getRaw(id)` | `lv_obj_t *` | No type check |
| `diagnostics()` | `const std::vector<XmlDiagnostic> &` | Errors and warnings |
| `hasErrors()` | `bool` | Returns `true` if errors exist |
| `sourceId()` | `const std::string &` | Root file identifier |
| `dependencies()` | `const std::vector<std::string> &` | Referenced Include files, deduplicated |

## Load Options

| `XmlLoadOptions` field | Type | Default | Description |
|---|---|---|---|
| `strict` | `bool` | `true` | Delete all created widgets on error; `false` keeps partial creation |
| `maxDepth` | `size_t` | `64` | Maximum nesting depth; root element is 1 |
| `maxNodes` | `size_t` | `4096` | Maximum element count, includes expanded Include content |
| `maxBytes` | `size_t` | `4194304` | Total bytes limit for root and all Include files |
| `maxIncludeDepth` | `size_t` | `32` | Maximum Include nesting depth |
| `sourceId` | `const char *` | `nullptr` | File identifier for string or callback input; used in diagnostics and relative path resolution |
| `sourceResolver` | `XmlSourceResolver` | `{}` | Custom Include file reader; uses local file when empty |

## Diagnostics

Each `XmlDiagnostic` contains `source`, `line`, `column`, `code`, `element`, `attribute`, and `message`. Template and deferred nodes report their line and column in the source XML file.

## Include

Split part of the UI into a separate file:

```xml
<VBox xmlns="urn:hiyui:ui">
  <Include src="parts/actions.xml"/>
</VBox>
```

```xml
<!-- parts/actions.xml -->
<HBox xmlns="urn:hiyui:ui" gap="8">
  <Button text="OK"/>
  <Button text="Cancel"/>
</HBox>
```

The included file can also contain only resources. In this case, `Include` must be a direct child of the widget, and the resources are visible only to that widget:

```xml
<VBox xmlns="urn:hiyui:ui">
  <Include src="parts/strings.xml"/>
  <Label text="{resource:includedTitle}"/>
</VBox>
```

```xml
<!-- parts/strings.xml -->
<String xmlns="urn:hiyui:ui" id="includedTitle" value="From Include"/>
```

- Each included file must declare its own `xmlns`; it does not inherit the namespace from the referencing file.
- Within a single load, each file is read only once. File changes require reloading to take effect.
- Circular references and exceeding limits are reported in diagnostics.

## Hot Reload

`XmlReloadHost` is fixed under a parent widget and replaces the entire widget tree on each reload:

```cpp
XmlReloadHost host(parent, context);
bool committed = host.reloadFromFile("ui/panel.xml");
```

| Method | Returns | Description |
|---|---|---|
| `reloadFromFile(path, options)` | `bool` | Load file |
| `reloadFromString(xml, options)` | `bool` | Load string |
| `reloadFromReader(reader, userData, options)` | `bool` | Load via callback |
| `get<T>(id)`, `getRaw(id)` | | Query current widget tree |
| `status()` | `XmlReloadStatus` | Result of the most recent load |
| `diagnostics()`, `sourceId()`, `dependencies()` | | Information from the most recent load |
| `reset()` | `void` | Delete the current widget tree; preserve context |

- Reload always uses strict mode. On success, the new tree replaces the old at the same position; on failure, the old tree is retained.
- Reload does not preserve widget state (input content, scroll position, etc.). Resources, bindings, and commands in `context` remain valid.
- After the parent is destroyed, reload returns `false` and `status()` returns `XmlReloadStatus::Failed`.

## XML Window

`XmlWindowLayout::fromFile` and `fromString` load files with `Window` as the root:

```xml
<Window xmlns="urn:hiyui:ui" title="Cross-platform Preview"
        width="960" height="640" borderless="true"
        titleBarLayout="Left" titleBarButtonStyle="MacOS">
  <VBox fill="both"><Label text="Shared Content"/></VBox>
</Window>
```

| Attribute | Values | Description |
|---|---|---|
| `titleBarLayout` | `PlatformDefault` (default), `Right`, `Left` | Button position and title alignment |
| `titleBarButtonStyle` | `PlatformDefault` (default), `Standard`, `MacOS` | Button appearance; independent of the runtime platform |

These attributes only apply when `borderless="true"`. See [Borderless Window](/en/window/borderless#title-bar). When using the `TitleBar` widget alone, the corresponding property names are `layout` and `buttonStyle`. When the window file has any errors, the window is not created.

## Related Pages

- [Data Binding and Commands](/en/xml/data-binding)
- [Custom Widgets](/en/xml/custom-widget)
- [Schema and Offline Validation](/en/xml/schema-tools)
- [C Language XML](/en/languages/c-xml)
