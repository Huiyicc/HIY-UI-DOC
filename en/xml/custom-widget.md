---
title: Custom XML Widgets
---

# Custom XML Widgets

Register your own widgets to XML, then use them like built-in widgets in XML.

```cpp
XmlModuleRegistrationOwner module(
    XmlRegistry::instance().registerModule({
        .namespaceUri = "urn:example:controls",
        .name = "Example Controls",
        .version = "1",
        .preferredPrefix = "controls",
    }));

XmlRegistrationOwner badge(
    registerLeafWidget<Badge, BadgeProps>(
        module.token(), "Badge", badgeFields, XmlChildMode::None,
        validateBadgeProperty, setBadgeProperty));
```

```xml
<VBox xmlns="urn:hiyui:ui" xmlns:controls="urn:example:controls">
  <controls:Badge text="Status" fontSize="14"/>
</VBox>
```

Registration, unregistration, and queries must be called on the UI thread. Field tools are in `xml_attr.h`, module and widget registration in `xml_registry.h`, and `register*Widget` in `xml_factory.h`.

## Modules and Widgets

- Modules are identified by namespace URI, widgets by tag name within a module.
- Tag names must be unique within a module; different modules can use the same tag name.
- Prefix can differ between files as long as the URI is the same. Using undeclared prefixes or unregistered URIs produces `UnknownTag`.
- `XmlModuleRegistrationOwner` destructor unregisters the module and all its widgets; `XmlRegistrationOwner` destructor unregisters only the corresponding widget. Widget owners must destruct before module owners.
- The registry copies module names, tag names, and field information. Callback functions and their `userData` must stay valid until the registration is released.

## Fields

`Props` must remain pure POD with all fields having default values:

```cpp
struct BadgeProps {
  const char *text = nullptr;
  uint32_t bg = HIYUI_DEFAULT;
  int fontSize = 14;
};
```

Field tools read default values from `Props{}` and generate type, range, and bindability information:

| Field Tool | Props Member Type |
|---|---|
| `xmlIntField` | Signed integer |
| `xmlUIntField` | Unsigned integer |
| `xmlBoolField` | `bool` |
| `xmlFloatField` | Floating-point |
| `xmlStringField` | `const char *` |
| `xmlPointerStringField` | `const void *` |
| `xmlColorField` | `uint32_t` |
| `xmlEnumField` | Enum |

```cpp
const XmlField badgeFields[] = {
    xmlStringField<BadgeProps, &BadgeProps::text>(
        "text", {.bindable = true, .description = "Display text.", .displayName = "Text"}),
    xmlColorField<BadgeProps, &BadgeProps::bg>("bg", nullptr,
        {.description = "Background color.", .displayName = "Background"}),
    xmlIntField<BadgeProps, &BadgeProps::fontSize>("fontSize", 0, 72,
        {.description = "Font size.", .displayName = "Size"}),
};
```

| `XmlAttributeOptions` Field | Description |
|---|---|
| `required` | Required field |
| `bindable` | Allow `{binding:...}` |
| `description` | Description |
| `displayName` | Name displayed in the designer; empty uses property name. XML always uses property name |

### Enums

Declare the XML syntax, corresponding value, and display text separately:

```cpp
const XmlEnumValue alignments[] = {
    {"Start", static_cast<int64_t>(Align::Start), "Start alignment"},
    {"Center", static_cast<int64_t>(Align::Center), "Center alignment"},
};
const XmlAttributeSpec alignment = xmlEnumAttribute("align", alignments,
    {.description = "Content alignment.", .displayName = "Alignment"});
```

The designer saves `Start`, `Center`. When display text is empty, the XML name is displayed.

### Editor Types in Designer

HIYDesignUI selects an editor based on attribute type. Once annotations are complete, new widgets need no additional adaptation. Annotations only affect display; loading still validates by type, range, and binding rules.

| Attribute Type | Edit Method |
|---|---|
| String, Identifier, Command, Resource, Source | Text input |
| Integer, UnsignedInteger, Number | Text and numeric stepper |
| Boolean, Enumeration | Selector |
| Color | Color palette and raw value input; can preserve theme colors, special values, and expressions |

## Child Elements

| Registration Function | Factory | Child Mode |
|---|---|---|
| `registerLeafWidget` | `init(parent)` | `None` or `WidgetChildren` |
| `registerContainerWidget` | `init(parent, props)` | `WidgetChildren` |
| `registerItemListWidget` | `init(parent)` plus item collector | `ItemList` |
| `registerChildHostWidget` | `init(parent)` plus child host | `WidgetChildren` |

`ItemList` item tags are in the same namespace as the widget. Item attributes are declared via `XmlAttributeSpec` array and do not support runtime binding:

```cpp
const XmlAttributeSpec itemAttributes[] = {
    xmlStringAttribute("text", {.required = true}),
    xmlIntAttribute("data"),
};
```

```xml
<List xmlns="urn:hiyui:ui">
  <Item text="Apple" data="1"/>
  <Item text="Banana" data="2"/>
</List>
```

## Bindable Attributes

Whether an attribute is bindable is determined by the field's `bindable` option; there is no separate whitelist.

- When a widget has any bindable attributes, you must provide both `propertyValidator` and `propertySetter`. `propertyValidator` only checks the value; `propertySetter` applies the checked value.
- For command events that need to carry the widget's current value, provide both `valueKind` and `valueReader`. Without them, the event value is `None`.

## Querying Registration Information

`XmlRegistry::snapshot()` returns a complete copy of registration information, including version number, common attributes, modules, widgets, attributes, default values, ranges, and enum values. After a module or widget is unregistered, previously obtained snapshots remain unchanged; new snapshots use the new version number.

Snapshots are used for property references, Schema export, and offline validation. Dynamic library discovery and loading are not the responsibility of HIY-UI's registry.

## Related Pages

- [Data Binding and Commands](/en/xml/data-binding)
- [Schema and Offline Validation](/en/xml/schema-tools)
- [Using XML in C](/en/languages/c-xml)
