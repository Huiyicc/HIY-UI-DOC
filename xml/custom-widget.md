---
title: 自定义 XML 组件
---

# 自定义 XML 组件

把自己的组件注册到 XML，之后就能像内置组件一样在 XML 中使用。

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
  <controls:Badge text="状态" fontSize="14"/>
</VBox>
```

注册、注销和查询都在 UI 线程调用。声明位置：字段工具在 `xml_attr.h`，模块和组件注册在 `xml_registry.h`，`register*Widget` 在 `xml_factory.h`。

## 模块与组件

- 模块用命名空间 URI 标识，组件用模块内的标签名标识。
- 同一模块内标签名不能重复；不同模块可以用相同标签名。
- 前缀可以在不同文件中不同，只要 URI 一致。使用未声明的前缀或未注册的 URI 会报 `UnknownTag`。
- `XmlModuleRegistrationOwner` 析构时注销模块和它的全部组件；`XmlRegistrationOwner` 析构时只注销对应组件。组件的 owner 要先于模块的 owner 析构。
- 注册表复制模块名、标签名和字段信息。回调函数及其 `userData` 要保持有效，直到注册被释放。

## 字段

`Props` 保持纯 POD，所有字段都有默认值：

```cpp
struct BadgeProps {
  const char *text = nullptr;
  uint32_t bg = HIYUI_DEFAULT;
  int fontSize = 14;
};
```

字段工具从 `Props{}` 读取默认值，并生成类型、范围和是否可绑定的信息：

| 字段工具 | `Props` 成员类型 |
|---|---|
| `xmlIntField` | 有符号整数 |
| `xmlUIntField` | 无符号整数 |
| `xmlBoolField` | `bool` |
| `xmlFloatField` | 浮点数 |
| `xmlStringField` | `const char *` |
| `xmlPointerStringField` | `const void *` |
| `xmlColorField` | `uint32_t` |
| `xmlEnumField` | 枚举 |

```cpp
const XmlField badgeFields[] = {
    xmlStringField<BadgeProps, &BadgeProps::text>(
        "text", {.bindable = true, .description = "显示文本。", .displayName = "文本"}),
    xmlColorField<BadgeProps, &BadgeProps::bg>("bg", nullptr,
        {.description = "背景颜色。", .displayName = "背景色"}),
    xmlIntField<BadgeProps, &BadgeProps::fontSize>("fontSize", 0, 72,
        {.description = "文字字号。", .displayName = "字号"}),
};
```

| `XmlAttributeOptions` 字段 | 说明 |
|---|---|
| `required` | 必填 |
| `bindable` | 允许 `{binding:...}` |
| `description` | 说明 |
| `displayName` | 设计器中显示的名称；为空时显示属性名。XML 中始终使用属性名 |

### 枚举

分别声明 XML 中的写法、对应的数值和显示文字：

```cpp
const XmlEnumValue alignments[] = {
    {"Start", static_cast<int64_t>(Align::Start), "起始对齐"},
    {"Center", static_cast<int64_t>(Align::Center), "居中对齐"},
};
const XmlAttributeSpec alignment = xmlEnumAttribute("align", alignments,
    {.description = "内容对齐方式。", .displayName = "对齐"});
```

设计器保存时仍写入 `Start`、`Center`。显示文字为空时显示 XML 中的写法。

### 设计器中的编辑方式

HIYDesignUI 按属性类型选择编辑器，新组件填好注解后无需额外适配。注解只影响显示，加载时仍按类型、范围和绑定规则校验。

| 属性类型 | 编辑方式 |
|---|---|
| String、Identifier、Command、Resource、Source | 文本输入 |
| Integer、UnsignedInteger、Number | 文本和数值步进 |
| Boolean、Enumeration | 选择器 |
| Color | 色板和原始值输入，可保留主题色、特殊值和表达式 |

## 子元素

| 注册函数 | 工厂 | 子元素 |
|---|---|---|
| `registerLeafWidget` | `init(parent)` | `None` 或 `WidgetChildren` |
| `registerContainerWidget` | `init(parent, props)` | `WidgetChildren` |
| `registerItemListWidget` | `init(parent)` 加条目收集函数 | `ItemList` |
| `registerChildHostWidget` | `init(parent)` 加子元素宿主 | `WidgetChildren` |

`ItemList` 的条目标签与组件在同一命名空间。条目属性用 `XmlAttributeSpec` 数组声明，不支持绑定：

```cpp
const XmlAttributeSpec itemAttributes[] = {
    xmlStringAttribute("text", {.required = true}),
    xmlIntAttribute("data"),
};
```

```xml
<List xmlns="urn:hiyui:ui">
  <Item text="苹果" data="1"/>
  <Item text="香蕉" data="2"/>
</List>
```

## 可绑定属性

是否可绑定由字段的 `bindable` 决定，没有另外的白名单。

- 组件有任何可绑定属性时，必须同时提供 `propertyValidator` 和 `propertySetter`。`propertyValidator` 只检查值，`propertySetter` 应用已通过检查的值。
- 命令事件需要带上组件当前值时，同时提供 `valueKind` 和 `valueReader`。两者缺少时，事件值为 `None`。

## 查询注册信息

`XmlRegistry::snapshot()` 返回注册信息的完整副本，包含版本号、通用属性、模块、组件、属性、默认值、范围和枚举值。之后模块或组件被注销，已取得的副本不变，新副本使用新的版本号。

副本用于属性参考、Schema 导出和离线校验。动态库的发现和加载不属于 Hiy-UI 注册表的职责。

## 相关页面

- [数据绑定与命令](/xml/data-binding)
- [Schema 与离线校验](/xml/schema-tools)
- [C 语言使用 XML](/languages/c-xml)
