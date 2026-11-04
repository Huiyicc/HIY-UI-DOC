---
title: Schema 与离线校验
---

# Schema 与离线校验

`XmlSchema` 保存全部 XML 组件的信息和文档规则。用它可以生成属性参考、给编辑器提供补全，或者在不创建界面的情况下校验 XML。

```sh
hiyui-xml schema hiyui.schema.xml
hiyui-xml validate hiyui.schema.xml ui/main.xml
```

## 构建

```sh
cmake -S . -B build -DHIYUI_ENABLE_XML_LAYOUT=ON -DHIYUI_BUILD_XML_TOOLS=ON
cmake --build build --target hiyui_xml_tool
```

`HIYUI_BUILD_XML_TOOLS` 需要同时开启 `HIYUI_ENABLE_XML_LAYOUT`。生成的程序名为 `hiyui-xml`，已静态链接 Hiy-UI。

## 输出格式

| 格式 | 内容 | 用途 |
|---|---|---|
| 专用 Schema XML | 完整信息：模块、组件、属性、默认值、范围、枚举、文档规则 | 保存和交换，其他格式都由它生成 |
| XSD | 单个命名空间的元素和属性 | XML 编辑器补全和基础检查 |
| Markdown | 按模块和组件列出的属性表 | 查阅 |

专用 Schema XML 的命名空间是 `urn:hiyui:xml-schema`。XSD 每次只导出一个命名空间，不能代替专用 Schema XML。属性的显示名和说明分别写在 `DisplayName` 和 `Description` 中；没有显示名的旧 Schema 仍可读取。

## 命令

| 命令 | 作用 |
|---|---|
| `hiyui-xml schema <output\|->` | 从内置组件生成专用 Schema XML |
| `hiyui-xml merge <output\|-> <schema>...` | 合并多个专用 Schema XML |
| `hiyui-xml xsd <schema> <namespace-uri> <output\|->` | 导出指定命名空间的 XSD |
| `hiyui-xml reference <schema> <output\|->` | 生成 Markdown 属性参考 |
| `hiyui-xml validate <schema> <xml>` | 校验布局或 Window XML |

输出路径写 `-` 表示写到标准输出。诊断信息写到标准错误，包含文件、行列、代码、元素和属性。

| 退出码 | 含义 |
|---|---|
| `0` | 成功，校验通过 |
| `1` | Schema 读取、生成或 XML 校验失败 |
| `2` | 参数错误或无法写入输出 |

```sh
# 合并内置组件和扩展组件
hiyui-xml merge designer.schema.xml hiyui.schema.xml extension.schema.xml

# 导出内置组件的 XSD
hiyui-xml xsd hiyui.schema.xml urn:hiyui:ui hiyui-ui.xsd
```

合并要求各 Schema 的文档规则和通用属性相同。同一命名空间的内容完全一致时只保留一份，不一致时返回退出码 `1` 并指出冲突的命名空间。合并结果的 `registryRevision` 为 `0`。

## 库接口

```cpp
XmlSchema schema = xmlSchemaFromRegistry(XmlRegistry::instance().snapshot());
XmlSchemaTextResult text = xmlSchemaToXml(schema);
XmlValidationResult result = xmlValidateFile("ui/main.xml", schema);
```

| 函数 | 作用 |
|---|---|
| `xmlSchemaFromRegistry(snapshot)` | 从注册信息生成 Schema |
| `xmlSchemaFromXml` | 读取专用 Schema XML |
| `xmlSchemaToXml` | 写出专用 Schema XML |
| `xmlMergeSchemas(inputs)` | 合并，规则与 `merge` 命令相同 |
| `xmlSchemaToXsd` | 导出 XSD |
| `xmlSchemaToMarkdown` | 导出 Markdown |
| `xmlValidate`、`xmlValidateFile` | 校验 XML |

结果带结构化诊断，有错误时 `valid()` 返回 `false`。校验结果的 `dependencies` 是去重后的 `Include` 文件，可用于文件监听。`XmlLoadOptions` 中的 `sourceResolver` 和各项上限同样适用于校验。

`registryRevision` 记录生成时注册表的版本号。之后注册状态变化，已生成的 Schema 不变。

## 校验内容

| 类别 | 检查项 |
|---|---|
| 基础 | XML 语法、命名空间、元素、属性类型、必填属性、子元素规则 |
| 绑定 | 属性是否允许绑定、字符串中的表达式、非字符串属性是否为完整表达式、`twoWay` 的目标 |
| 资源 | 资源是否在直接子元素位置、`id` 是否必填、同层 `id` 是否重复、`Style` 的状态、`Include` 的资源根元素 |
| 列表 | `ItemList`、`ItemTree`、`Repeater`：唯一的 `ItemTemplate` 和组件根、`items` 表达式、`{item:...}` 的位置、模板内不能有 `id`、不能嵌套 |
| 其他 | `Window`、`Include`、加载上限 |

校验不创建界面，也不读取 `XmlContext`。`resource`、`binding`、`collection` 的名称是否存在由运行时决定，离线只检查表达式写法和位置。

XSD 包含资源子元素和 `Template` 子元素的结构。跨命名空间引用和完整的文档语义用 `hiyui-xml validate` 或 `xmlValidate` 检查。

## 设计器

HIYDesignUI 从注册信息读取属性的显示名、说明、类型、范围和默认值，生成属性面板。显示名不影响保存的 XML 属性名和枚举值，见 [自定义组件](/xml/custom-widget#字段)。

- `hiyui-xml schema` 只包含内置组件。每个扩展导出各自的 Schema，设计器把它们交给 `merge`，组件面板读取合并结果，不需要链接扩展的组件类型。
- 需要在设计器进程中使用的自定义模块，通过公开的注册接口注册，再用 `snapshot()` 和 `xmlSchemaFromRegistry` 生成 Schema。注册或注销后重新取 `snapshot()`，已有的副本可继续用于当前文档。
- 动态库的发现、加载和卸载由设计器管理，Hiy-UI 不加载动态库，也不监听文件。
- 文件变化后由设计器调用 `XmlReloadHost` 重载，成功时替换，失败时回滚。`sourceId()` 和 `dependencies()` 给出最近一次加载的根文件和 `Include` 文件。

## 相关页面

- [XML 布局快速上手](/xml/quick-start)
- [自定义 XML 组件](/xml/custom-widget)
- [C 语言使用 XML](/languages/c-xml)
