---
title: Schema and Offline Validation
---

# Schema and Offline Validation

`XmlSchema` holds information about all XML widgets and document rules. Use it to generate property references, provide editor completion, or validate XML without creating a UI.

```sh
hiyui-xml schema hiyui.schema.xml
hiyui-xml validate hiyui.schema.xml ui/main.xml
```

## Build

```sh
cmake -S . -B build -DHIYUI_ENABLE_XML_LAYOUT=ON -DHIYUI_BUILD_XML_TOOLS=ON
cmake --build build --target hiyui_xml_tool
```

`HIYUI_BUILD_XML_TOOLS` requires `HIYUI_ENABLE_XML_LAYOUT` to be enabled. The output program is named `hiyui-xml` and is statically linked with HIY-UI.

## Output Format

| Format | Content | Purpose |
|---|---|---|
| Dedicated Schema XML | Complete information: modules, widgets, properties, defaults, ranges, enums, document rules | Save and exchange; other formats are generated from this |
| XSD | Elements and properties of a single namespace | XML editor completion and basic validation |
| Markdown | Property tables grouped by module and widget | Reference |

The dedicated Schema XML namespace is `urn:hiyui:xml-schema`. XSD exports one namespace at a time and cannot replace the dedicated Schema XML. Property display names and descriptions are written in `DisplayName` and `Description` respectively; older Schema without display names can still be read.

## Commands

| Command | Purpose |
|---|---|
| `hiyui-xml schema <output\|->` | Generate dedicated Schema XML from built-in widgets |
| `hiyui-xml merge <output\|-> <schema>...` | Merge multiple dedicated Schema XMLs |
| `hiyui-xml xsd <schema> <namespace-uri> <output\|->` | Export XSD for specified namespace |
| `hiyui-xml reference <schema> <output\|->` | Generate Markdown property reference |
| `hiyui-xml validate <schema> <xml>` | Validate layout or Window XML |

Use `-` for output path to write to stdout. Diagnostics are written to stderr and include file, line, column, code, element, and property.

| Exit Code | Meaning |
|---|---|
| `0` | Success, validation passed |
| `1` | Schema read, generation, or XML validation failed |
| `2` | Argument error or unable to write output |

```sh
# Merge built-in and extension widgets
hiyui-xml merge designer.schema.xml hiyui.schema.xml extension.schema.xml

# Export XSD for built-in widgets
hiyui-xml xsd hiyui.schema.xml urn:hiyui:ui hiyui-ui.xsd
```

Merge requires identical document rules and common properties across all input Schemas. When content in the same namespace is identical, it is kept once. When content differs, the merge returns exit code `1` and indicates the conflicting namespace. The result's `registryRevision` is `0`.

## Library API

```cpp
XmlSchema schema = xmlSchemaFromRegistry(XmlRegistry::instance().snapshot());
XmlSchemaTextResult text = xmlSchemaToXml(schema);
XmlValidationResult result = xmlValidateFile("ui/main.xml", schema);
```

| Function | Purpose |
|---|---|
| `xmlSchemaFromRegistry(snapshot)` | Generate Schema from registry information |
| `xmlSchemaFromXml` | Read dedicated Schema XML |
| `xmlSchemaToXml` | Write dedicated Schema XML |
| `xmlMergeSchemas(inputs)` | Merge; rules same as `merge` command |
| `xmlSchemaToXsd` | Export XSD |
| `xmlSchemaToMarkdown` | Export Markdown |
| `xmlValidate`, `xmlValidateFile` | Validate XML |

Results include structured diagnostics; `valid()` returns `false` on error. The validation result's `dependencies` is a deduplicated list of `Include` files, which can be used for file watching. The `sourceResolver` and limits in `XmlLoadOptions` apply to validation as well.

`registryRevision` records the registry version at the time of generation. When registry state changes afterward, newly generated Schemas are unchanged.

## Validation Coverage

| Category | Checks |
|---|---|
| Basic | XML syntax, namespaces, elements, property types, required properties, child element rules |
| Binding | Whether properties allow `binding`, expressions in strings, whether non-string properties are complete expressions, targets of `twoWay` |
| Resources | Whether `resource` is in direct child positions, whether `id` is required, whether `id` duplicates at the same level, `Style` states, `Include` root elements |
| Lists | `ItemList`, `ItemTree`, `Repeater`: unique `ItemTemplate` and widget root, `items` expressions, `{item:...}` position restrictions, templates cannot have `id`, cannot nest |
| Other | `Window`, `Include`, loading limits |

Validation does not create a UI or read `XmlContext`. Whether `resource`, `binding`, and `collection` names exist is determined at runtime; offline validation only checks expression syntax and position.

XSD includes the structure of `resource` children and `Template` children. Cross-namespace references and complete document semantics are checked by `hiyui-xml validate` or `xmlValidate`.

## Designer

HIYDesignUI reads property display name, description, type, range, and default value from registry information to generate the property panel.

- `hiyui-xml schema` contains only built-in widgets. Each extension exports its own Schema; the designer passes them to `merge`, and the component panel reads the merged result without needing to link extension widget types.
- Custom modules that need to be used in the designer process are registered through the public registration API, then generate Schema using `snapshot()` and `xmlSchemaFromRegistry`. After registration or unregistration, call `snapshot()` again; existing copies can continue to be used for the current document.
- Discovery, loading, and unloading of dynamic libraries are managed by the designer. HIY-UI does not load dynamic libraries or monitor files.
- After a file changes, the designer calls `XmlReloadHost` to reload. On success, replace; on failure, rollback. `sourceId()` and `dependencies()` return the root file and `Include` files of the most recent load.

## Related Pages

- [XML Layout Quick Start](/en/xml/quick-start)
- [Custom XML Widgets](/en/xml/custom-widget)
- [C Using XML](/en/languages/c-xml)
