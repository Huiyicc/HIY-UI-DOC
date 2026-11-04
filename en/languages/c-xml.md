---
title: C Language with XML
---

# C Language with XML

Load XML layouts via C interface and register custom XML components. Interface declared in `<hiyui/c/xml.h>`; call on UI thread. C++ version in [XML Layout](/en/xml/quick-start).

```c
static const char xml[] = "<Label xmlns=\"urn:hiyui:ui\" text=\"Status\"/>";

hiyui_xml_load_options_t options = HIYUI_XML_LOAD_OPTIONS_INIT;
options.source_id = "memory:/status.xml";

hiyui_xml_layout_t *layout = hiyui_xml_layout_from_string(parent, xml, context, &options);
```

## Struct Initialization

Structs with `struct_size` and `abi_version` must use corresponding `HIYUI_XML_*_INIT` macro; `struct_size` must equal current struct size. Current ABI version `HIYUI_XML_ABI_VERSION` (v1); incompatible with old structs.

## Context

| Function | Purpose |
|---|---|
| `hiyui_xml_context_create`, `destroy` | Create, destroy context |
| `hiyui_xml_context_set_resource`, `set_style`, `set_binding` | Set resource, style, binding |
| `hiyui_xml_context_update_binding` | Update binding; return result handle |
| `hiyui_xml_context_last_binding_result` | Last synchronous update result |
| `hiyui_xml_context_register_command` | Register command |
| `hiyui_xml_context_register_menu_resource`, `remove_menu_resource` | Register, remove menu resource |
| `hiyui_xml_context_set_collection` | Replace list data |
| `hiyui_xml_context_append_collection_item`, `insert_collection_item` | Append, insert list item |
| `hiyui_xml_context_replace_collection_item`, `remove_collection_item` | Replace, delete list item |
| `hiyui_xml_context_clear_collection` | Clear list |

Expression and command meanings in [Data Binding and Commands](/en/xml/data-binding).

Read binding update results with `hiyui_xml_binding_result_status`, `target_count`, `updated_count`; call `hiyui_xml_binding_result_destroy` after.

List items comprise string fields; field names and values copied at set time; `index` reserved field:

```c
hiyui_xml_collection_field_t fields[] = {{"id", "track-01"}, {"title", "Night Drive"}};
hiyui_xml_collection_item_t items[] = {{fields, 2}};

hiyui_xml_collection_result_t *result =
    hiyui_xml_context_set_collection(context, "playlist", items, 1);
hiyui_xml_collection_result_destroy(result);
```

Read result with `hiyui_xml_collection_result_status`, `item_count`, `updated_repeater_count`. Any `Repeater` creation failure leaves data and UI unchanged.

### Menu Resources

SDL backend only; returns 0 if unavailable. Names, menu structure, `text`, `shortcut` copied at register; same-name register replaces. `icon_src` image must remain valid until menu removed or context destroyed.

```c
static void on_undo(hiyui_widget_t *owner) { /* ... */ }

hiyui_context_menu_item_t items[] = {
    {.text = "Undo", .shortcut = "Ctrl+Z", .action = on_undo},
};
int registered = hiyui_xml_context_register_menu_resource(
    context, "editMenu", items, 1, HIYUI_POPUP_MODE_INLINE);
```

Reference in XML with `contextMenu="editMenu"`.

## Load

| Function | Purpose |
|---|---|
| `hiyui_xml_layout_from_file`, `from_string`, `from_memory`, `from_reader` | Load layout |
| `hiyui_xml_window_from_file`, `from_string` | Load `Window` file |
| `hiyui_xml_reload_host_create`, `reload_*`, `destroy` | Hot reload |

Hot reload:

```c
hiyui_xml_reload_host_t *host = hiyui_xml_reload_host_create(parent, context);

if (!hiyui_xml_reload_host_reload_string(host, xml, &options)) {
    size_t count = hiyui_xml_reload_host_diagnostic_count(host);
}

hiyui_xml_reload_host_destroy(host);
```

- Reload always uses strict mode; success replaces, failure retains current.
- Diagnostics and source ID strings invalid after next reload, reset, or host destroy. Component handles invalid after successful reload, reset, or destroy.
- Custom `Include` read function returns `hiyui_xml_source_t` initialized with `HIYUI_XML_SOURCE_INIT`; strings valid only during callback; library copies.

## Register Module

Modules identified by namespace URI:

```c
hiyui_xml_module_spec_t module = HIYUI_XML_MODULE_SPEC_INIT;
module.namespace_uri = "urn:example:controls";
module.name = "Example Controls";
module.version = "1";
module.preferred_prefix = "controls";

hiyui_xml_registration_t module_reg = hiyui_xml_register_module(&module);
if (module_reg.status != HIYUI_XML_REGISTRATION_SUCCESS)
  return 0;
```

`preferred_prefix` tool display only; XML lookup by URI. `hiyui_xml_unregister_module` removes module and all components.

## Attributes

`hiyui_xml_attribute_spec_t` describes attribute name, type, required, bindable, default, range, enum values, description, display name. Strings copied at registration. `display_name` `NULL` or empty shows `name`; display only.

```c
static const hiyui_xml_enum_value_t size_values[] = {
    {"Small", 0, "小"}, {"Medium", 1, "中"}, {"Large", 2, "大"},
};

hiyui_xml_attribute_spec_t attributes[2] = {
    HIYUI_XML_ATTRIBUTE_SPEC_INIT, HIYUI_XML_ATTRIBUTE_SPEC_INIT,
};
attributes[0].name = "text";
attributes[0].required = 1;
attributes[0].bindable = 1;
attributes[0].display_name = "文本";
attributes[1].name = "size";
attributes[1].kind = HIYUI_XML_ATTRIBUTE_ENUMERATION;
attributes[1].enum_values = size_values;
attributes[1].enum_value_count = 3;
attributes[1].has_default = 1;
attributes[1].default_integer = 1;
```

| `kind` | Value |
|---|---|
| `HIYUI_XML_ATTRIBUTE_STRING` | Any string |
| `HIYUI_XML_ATTRIBUTE_INTEGER` | Signed int; range `min_integer`, `max_integer` |
| `HIYUI_XML_ATTRIBUTE_UNSIGNED_INTEGER` | Unsigned int; max `max_unsigned_integer` |
| `HIYUI_XML_ATTRIBUTE_NUMBER` | Number; range `min_number`, `max_number` |
| `HIYUI_XML_ATTRIBUTE_BOOLEAN` | `true`, `false`, `1`, `0`, `yes`, `no` |
| `HIYUI_XML_ATTRIBUTE_COLOR` | Color, color sentinel, or theme role |
| `HIYUI_XML_ATTRIBUTE_ENUMERATION` | Name from `enum_values` |
| `HIYUI_XML_ATTRIBUTE_IDENTIFIER` | Non-empty identifier |
| `HIYUI_XML_ATTRIBUTE_COMMAND` | Non-empty command name |
| `HIYUI_XML_ATTRIBUTE_RESOURCE` | Non-empty resource name |
| `HIYUI_XML_ATTRIBUTE_SOURCE` | Non-empty source string |

## Register Component

```c
hiyui_xml_widget_spec_t spec = HIYUI_XML_WIDGET_SPEC_INIT;
spec.local_name = "Badge";
spec.factory = badge_factory;
spec.child_mode = HIYUI_XML_CHILD_NONE;
spec.attributes = attributes;
spec.attribute_count = 2;
spec.property_validator = badge_property_validator;
spec.property_setter = badge_property_setter;

hiyui_xml_registration_t widget_reg = hiyui_xml_register_widget(module_reg.token, &spec);
if (widget_reg.status != HIYUI_XML_REGISTRATION_SUCCESS) {
  hiyui_xml_unregister_module(module_reg.token);
  return 0;
}
```

| `hiyui_xml_widget_spec_t` Field | Description |
|---|---|
| `local_name` | Tag name without prefix |
| `factory` | Create one direct child |
| `child_mode` | `None`, `Widgets`, `ItemList`, or `ItemTree` |
| `item_tag` | Item tag for `ItemList`, `ItemTree` |
| `item_collector` | Item collection callback for `ItemList` |
| `tree_item_collector` | Recursive collection for `ItemTree` |
| `item_allows_children` | `ItemList` items contain components |
| `attributes` | Component attributes |
| `item_attributes` | Item attributes |
| `top_item_attributes` | `ItemTree` top-level attributes; empty uses `item_attributes` |
| `property_validator`, `property_setter` | Runtime binding check and apply callbacks |
| `value_kind`, `value_reader` | Command event value type and read callback |
| `user_data`, `destroy_user_data` | Callback data and release function |
| `resource_only` | `ItemTree` only; internal resource element; no `factory`, `tree_item_collector` |

- Registration success transfers `user_data` ownership; called on unregister after all loads end. Failure leaves with caller.
- Component unregister stops new loads; existing bindings stop calling setter.
- Regular `ItemTree` must provide both `factory` and `tree_item_collector`.
- `tree_item_collector` receives top-level `hiyui_xml_tree_item_t` array; each node provides children via `children`, `child_count`. Node and attribute pointers valid only during callback.
- Dynamic library discovery, load, unload by application; Hiy-UI provides registration token only.

```c
hiyui_xml_widget_spec_t tree = HIYUI_XML_WIDGET_SPEC_INIT;
tree.local_name = "TreeMenu";
tree.factory = tree_menu_factory;
tree.child_mode = HIYUI_XML_CHILD_ITEM_TREE;
tree.item_tag = "Item";
tree.tree_item_collector = collect_menu_tree;
tree.item_attributes = item_attributes;
tree.item_attribute_count = item_attribute_count;
tree.top_item_attributes = root_attributes;
tree.top_item_attribute_count = root_attribute_count;
```

### Factory

Factory must create one direct child under `parent`. `child_host` empty mounts child elements under `obj`; non-empty must be `obj` or descendant. Generic attributes applied by loader after factory returns.

```c
static hiyui_xml_widget_result_t badge_factory(
    hiyui_widget_t *parent, const hiyui_xml_attr_t *attrs, size_t attr_count,
    hiyui_xml_factory_context_t *context, void *user_data) {
  const char *text = hiyui_xml_attr_get(attrs, attr_count, "text");
  if (!text) {
    hiyui_xml_factory_context_error(context, HIYUI_XML_INVALID_ATTRIBUTE, "text",
                                    "text is required");
    return (hiyui_xml_widget_result_t){0};
  }
  hiyui_widget_t *label = hiyui_label_create(parent, &(hiyui_label_props_t){.text = text});
  return (hiyui_xml_widget_result_t){.obj = label};
}
```

## Query Registration Info

`hiyui_xml_registry_snapshot_create` returns complete copy of registration info; call `hiyui_xml_registry_snapshot_destroy` after. Unregistered modules/components keep existing snapshots unchanged.

| Function | Reads |
|---|---|
| `hiyui_xml_registry_snapshot_revision` | Version |
| `hiyui_xml_registry_snapshot_get_module` | Namespace and module info |
| `hiyui_xml_registry_snapshot_get_widget` | Tag name, child mode, attribute count |
| `hiyui_xml_registry_snapshot_get_common_attribute` | Common attribute |
| `hiyui_xml_registry_snapshot_get_widget_attribute` | Component, item, or top-level attribute |
| `hiyui_xml_registry_snapshot_get_widget_enum_value` | Enum value |

Read order: module, component, attribute, enum value. Returned `display_name` strings borrowed until snapshot destroy; `NULL` if unset. Recompile with corresponding version header after library upgrade.

## Related Pages

- [C Binding](/en/languages/c)
- [XML Layout](/en/xml/quick-start)
- [Custom XML Component](/en/xml/custom-widget)
- [Data Binding and Commands](/en/xml/data-binding)
