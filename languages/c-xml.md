---
title: C 语言使用 XML
---

# C 语言使用 XML

用 C 接口加载 XML 布局，并注册自己的 XML 组件。接口声明在 `<hiyui/c/xml.h>`，在 UI 线程调用。C++ 版本见 [XML 布局](/xml/quick-start)。

```c
static const char xml[] = "<Label xmlns=\"urn:hiyui:ui\" text=\"状态\"/>";

hiyui_xml_load_options_t options = HIYUI_XML_LOAD_OPTIONS_INIT;
options.source_id = "memory:/status.xml";

hiyui_xml_layout_t *layout = hiyui_xml_layout_from_string(parent, xml, context, &options);
```

## 初始化结构体

带 `struct_size` 和 `abi_version` 的结构体，必须用对应的 `HIYUI_XML_*_INIT` 宏初始化，`struct_size` 要等于当前结构体大小。当前 ABI 版本是 `HIYUI_XML_ABI_VERSION`（v1），不兼容旧结构。

## 上下文

| 函数 | 作用 |
|---|---|
| `hiyui_xml_context_create`、`destroy` | 创建、销毁上下文 |
| `hiyui_xml_context_set_resource`、`set_style`、`set_binding` | 设置资源、样式、绑定值 |
| `hiyui_xml_context_update_binding` | 更新绑定值，返回结果句柄 |
| `hiyui_xml_context_last_binding_result` | 最近一次同步更新的结果 |
| `hiyui_xml_context_register_command` | 注册命令 |
| `hiyui_xml_context_register_menu_resource`、`remove_menu_resource` | 注册、移除菜单资源 |
| `hiyui_xml_context_set_collection` | 替换列表数据 |
| `hiyui_xml_context_append_collection_item`、`insert_collection_item` | 追加、插入列表项 |
| `hiyui_xml_context_replace_collection_item`、`remove_collection_item` | 替换、删除列表项 |
| `hiyui_xml_context_clear_collection` | 清空列表 |

各表达式和命令的含义见 [数据绑定与命令](/xml/data-binding)。

绑定更新结果用 `hiyui_xml_binding_result_status`、`target_count`、`updated_count` 读取，使用后调用 `hiyui_xml_binding_result_destroy`。

列表项由字符串字段组成，字段名和值在设置时复制，`index` 是保留字段名：

```c
hiyui_xml_collection_field_t fields[] = {{"id", "track-01"}, {"title", "Night Drive"}};
hiyui_xml_collection_item_t items[] = {{fields, 2}};

hiyui_xml_collection_result_t *result =
    hiyui_xml_context_set_collection(context, "playlist", items, 1);
hiyui_xml_collection_result_destroy(result);
```

用 `hiyui_xml_collection_result_status`、`item_count`、`updated_repeater_count` 读取结果。任一 `Repeater` 创建失败时，数据和界面都保持不变。

### 菜单资源

仅在 SDL 后端可用，不可用时返回 0。名称、菜单结构、`text` 和 `shortcut` 在注册时复制，同名注册会替换。`icon_src` 指向的图片要保持有效，直到菜单被移除或上下文销毁。

```c
static void on_undo(hiyui_widget_t *owner) { /* ... */ }

hiyui_context_menu_item_t items[] = {
    {.text = "撤销", .shortcut = "Ctrl+Z", .action = on_undo},
};
int registered = hiyui_xml_context_register_menu_resource(
    context, "editMenu", items, 1, HIYUI_POPUP_MODE_INLINE);
```

XML 中用 `contextMenu="editMenu"` 引用。

## 加载

| 函数 | 作用 |
|---|---|
| `hiyui_xml_layout_from_file`、`from_string`、`from_memory`、`from_reader` | 加载布局 |
| `hiyui_xml_window_from_file`、`from_string` | 加载 `Window` 文件 |
| `hiyui_xml_reload_host_create`、`reload_*`、`destroy` | 热重载 |

热重载：

```c
hiyui_xml_reload_host_t *host = hiyui_xml_reload_host_create(parent, context);

if (!hiyui_xml_reload_host_reload_string(host, xml, &options)) {
    size_t count = hiyui_xml_reload_host_diagnostic_count(host);
}

hiyui_xml_reload_host_destroy(host);
```

- 重载始终使用严格模式，成功时替换，失败时保留当前内容。
- 诊断和 source ID 字符串在下一次重载、重置或宿主销毁后失效。组件句柄在重载成功、重置或销毁后失效。
- 自定义 `Include` 读取函数返回的 `hiyui_xml_source_t` 用 `HIYUI_XML_SOURCE_INIT` 初始化，其中的字符串只需在回调期间有效，库会复制。

## 注册模块

模块用命名空间 URI 标识：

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

`preferred_prefix` 只用于工具显示，XML 按 URI 查找模块。`hiyui_xml_unregister_module` 注销模块及其全部组件。

## 属性

`hiyui_xml_attribute_spec_t` 描述属性的名称、类型、是否必填、是否可绑定、默认值、范围、枚举值、说明和显示名。字符串在注册时复制。`display_name` 为 `NULL` 或空串时显示 `name`，只影响显示。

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

| `kind` | 值 |
|---|---|
| `HIYUI_XML_ATTRIBUTE_STRING` | 任意字符串 |
| `HIYUI_XML_ATTRIBUTE_INTEGER` | 有符号整数，范围 `min_integer`、`max_integer` |
| `HIYUI_XML_ATTRIBUTE_UNSIGNED_INTEGER` | 无符号整数，上限 `max_unsigned_integer` |
| `HIYUI_XML_ATTRIBUTE_NUMBER` | 数值，范围 `min_number`、`max_number` |
| `HIYUI_XML_ATTRIBUTE_BOOLEAN` | `true`、`false`、`1`、`0`、`yes`、`no` |
| `HIYUI_XML_ATTRIBUTE_COLOR` | 颜色、颜色哨兵值或主题角色 |
| `HIYUI_XML_ATTRIBUTE_ENUMERATION` | `enum_values` 中的名称 |
| `HIYUI_XML_ATTRIBUTE_IDENTIFIER` | 非空标识符 |
| `HIYUI_XML_ATTRIBUTE_COMMAND` | 非空命令名 |
| `HIYUI_XML_ATTRIBUTE_RESOURCE` | 非空资源名 |
| `HIYUI_XML_ATTRIBUTE_SOURCE` | 非空来源字符串 |

## 注册组件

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

| `hiyui_xml_widget_spec_t` 字段 | 说明 |
|---|---|
| `local_name` | 标签名，不含前缀 |
| `factory` | 创建一个直接子组件 |
| `child_mode` | `None`、`Widgets`、`ItemList` 或 `ItemTree` |
| `item_tag` | `ItemList`、`ItemTree` 的条目标签名 |
| `item_collector` | `ItemList` 的条目收集回调 |
| `tree_item_collector` | `ItemTree` 的递归收集回调 |
| `item_allows_children` | `ItemList` 的条目是否可以包含组件 |
| `attributes` | 组件属性 |
| `item_attributes` | 条目属性 |
| `top_item_attributes` | `ItemTree` 顶层条目的属性；为空时用 `item_attributes` |
| `property_validator`、`property_setter` | 运行时绑定的检查和应用回调 |
| `value_kind`、`value_reader` | 命令事件值的类型和读取回调 |
| `user_data`、`destroy_user_data` | 回调数据及其释放函数 |
| `resource_only` | 仅限 `ItemTree`，由加载器内部处理的资源元素；不能提供 `factory` 和 `tree_item_collector` |

- 注册成功后，注册表接管 `user_data`，注销且所有加载都结束后调用 `destroy_user_data`。注册失败时仍归调用方所有。
- 注销组件后，新的加载不再识别该组件，已有绑定不再调用其 setter。
- 普通 `ItemTree` 必须同时提供 `factory` 和 `tree_item_collector`。
- `tree_item_collector` 收到顶层 `hiyui_xml_tree_item_t` 数组，每个节点用 `children` 和 `child_count` 给出子项。节点和属性指针只在回调期间有效。
- 动态库的发现、加载和卸载由上层应用负责，Hiy-UI 只提供注册令牌。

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

### 工厂

工厂必须在 `parent` 下创建一个直接子组件。`child_host` 为空时子元素挂到 `obj` 下，非空时必须是 `obj` 或它的后代。通用属性由加载器在工厂返回后统一应用。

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

## 查询注册信息

`hiyui_xml_registry_snapshot_create` 返回注册信息的完整副本，使用后调用 `hiyui_xml_registry_snapshot_destroy`。模块或组件注销后，已有副本保持不变。

| 函数 | 读取 |
|---|---|
| `hiyui_xml_registry_snapshot_revision` | 版本号 |
| `hiyui_xml_registry_snapshot_get_module` | 命名空间和模块信息 |
| `hiyui_xml_registry_snapshot_get_widget` | 标签名、子元素模式、属性数量 |
| `hiyui_xml_registry_snapshot_get_common_attribute` | 通用属性 |
| `hiyui_xml_registry_snapshot_get_widget_attribute` | 组件、条目或顶层条目的属性 |
| `hiyui_xml_registry_snapshot_get_widget_enum_value` | 枚举值 |

读取顺序为模块、组件、属性、枚举值。返回的 `display_name` 字符串借用至副本销毁，未设置时为 `NULL`。升级库后，要用对应版本的头文件重新编译。

## 相关页面

- [C 绑定](/languages/c)
- [XML 布局](/xml/quick-start)
- [自定义 XML 组件](/xml/custom-widget)
- [数据绑定与命令](/xml/data-binding)
