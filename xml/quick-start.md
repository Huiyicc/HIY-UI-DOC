---
title: XML 布局快速上手
---

# XML 布局快速上手

用 XML 描述界面，运行时加载生成组件树。适合界面与代码分离、修改后热重载。

```xml
<!-- ui/panel.xml -->
<VBox xmlns="urn:hiyui:ui" padding="16" gap="8">
  <Label id="title" text="{resource:title}"/>
  <Button text="关闭" onClick="onClose"/>
</VBox>
```

```cpp
XmlContext context;
context.setResource("title", "设置");
context.registerCommand("onClose", onClose, userData);

XmlLayout layout = XmlLayout::fromFile(parent, "ui/panel.xml", context);
Ref<Label> title = layout.get<Label>("title");
```

构建选项 `HIYUI_ENABLE_XML_LAYOUT` 默认为 `ON`。加载在 UI 线程同步完成。

内置组件的命名空间是 `urn:hiyui:ui`，通常写成根元素的默认 `xmlns`。前缀只是当前文件中的别名，组件按命名空间 URI 和标签名查找。

## 加载

| 方法 | 输入 |
|---|---|
| `XmlLayout::fromFile(parent, path, context, options)` | 文件路径 |
| `XmlLayout::fromString(parent, xml, context, options)` | 字符串 |
| `XmlLayout::fromReader(parent, reader, userData, context, options)` | 读取回调 |

`parent` 可以是 `Widget &` 或 `Ref<T>`。`context` 和 `options` 可以省略。

`XmlLayout` 只用于查询，销毁它不会删除组件。组件或其父组件销毁后，`get()` 返回空引用；根组件销毁后，`layout` 转为 `bool` 时为 `false`。

| 方法 | 返回 | 说明 |
|---|---|---|
| `get<T>(id)` | `Ref<T>` | 按 `id` 取组件；不存在、已销毁或类型不符时为空 |
| `getRaw(id)` | `lv_obj_t *` | 不检查类型 |
| `diagnostics()` | `const std::vector<XmlDiagnostic> &` | 错误和警告 |
| `hasErrors()` | `bool` | 有错误时为 `true` |
| `sourceId()` | `const std::string &` | 根文件的标识 |
| `dependencies()` | `const std::vector<std::string> &` | 引用的 `Include` 文件，已去重 |

## 加载选项

| `XmlLoadOptions` 字段 | 类型 | 默认值 | 说明 |
|---|---|---|---|
| `strict` | `bool` | `true` | 出错时删除本次创建的全部组件；`false` 时保留已创建的部分 |
| `maxDepth` | `size_t` | `64` | 嵌套深度上限，根元素为 1 |
| `maxNodes` | `size_t` | `4096` | 元素数量上限，包括 `Include` 展开的内容 |
| `maxBytes` | `size_t` | `4194304` | 根文件和全部 `Include` 的合计字节上限 |
| `maxIncludeDepth` | `size_t` | `32` | `Include` 嵌套层数上限 |
| `sourceId` | `const char *` | `nullptr` | 为字符串或回调输入指定文件标识，用于诊断和解析相对路径 |
| `sourceResolver` | `XmlSourceResolver` | `{}` | 自定义 `Include` 文件的读取方式；为空时读取本地文件 |

## 诊断

每条 `XmlDiagnostic` 包含 `source`、`line`、`column`、`code`、`element`、`attribute` 和 `message`。模板和延迟创建的节点也报告其所在 XML 文件中的行列。

## Include

把一部分界面拆到单独的文件：

```xml
<VBox xmlns="urn:hiyui:ui">
  <Include src="parts/actions.xml"/>
</VBox>
```

```xml
<!-- parts/actions.xml -->
<HBox xmlns="urn:hiyui:ui" gap="8">
  <Button text="确定"/>
  <Button text="取消"/>
</HBox>
```

被引用的文件也可以只包含资源，此时 `Include` 必须是组件的直接子元素，资源只对该组件可见：

```xml
<VBox xmlns="urn:hiyui:ui">
  <Include src="parts/strings.xml"/>
  <Label text="{resource:includedTitle}"/>
</VBox>
```

```xml
<!-- parts/strings.xml -->
<String xmlns="urn:hiyui:ui" id="includedTitle" value="来自 Include"/>
```

- 每个被引用的文件必须自己声明 `xmlns`，不继承引用方的命名空间。
- 同一次加载中，同一个文件只读取一次。修改文件后需要重新加载才能生效。
- 循环引用和超出上限会记入诊断。

## 热重载

`XmlReloadHost` 固定挂在一个父组件下，每次重载替换整棵组件树：

```cpp
XmlReloadHost host(parent, context);
bool committed = host.reloadFromFile("ui/panel.xml");
```

| 方法 | 返回 | 说明 |
|---|---|---|
| `reloadFromFile(path, options)` | `bool` | 加载文件 |
| `reloadFromString(xml, options)` | `bool` | 加载字符串 |
| `reloadFromReader(reader, userData, options)` | `bool` | 通过回调加载 |
| `get<T>(id)`、`getRaw(id)` | | 查询当前组件树 |
| `status()` | `XmlReloadStatus` | 最近一次加载的结果 |
| `diagnostics()`、`sourceId()`、`dependencies()` | | 最近一次加载的信息 |
| `reset()` | `void` | 删除当前组件树，保留 `context` |

- 重载始终使用严格模式。成功时新组件树替换旧的，位置不变；失败时保留旧组件树。
- 重载不保留组件状态（输入内容、滚动位置等）。`context` 中的资源、绑定和命令继续有效。
- 父组件销毁后，重载返回 `false`，`status()` 为 `XmlReloadStatus::Failed`。

## XML 窗口

`XmlWindowLayout::fromFile` 和 `fromString` 加载以 `Window` 为根的文件：

```xml
<Window xmlns="urn:hiyui:ui" title="跨平台预览"
        width="960" height="640" borderless="true"
        titleBarLayout="Left" titleBarButtonStyle="MacOS">
  <VBox fill="both"><Label text="共享内容"/></VBox>
</Window>
```

| 属性 | 可选值 | 说明 |
|---|---|---|
| `titleBarLayout` | `PlatformDefault`（默认）、`Right`、`Left` | 按钮位置和标题对齐 |
| `titleBarButtonStyle` | `PlatformDefault`（默认）、`Standard`、`MacOS` | 按钮外观，可以与运行平台不同 |

这两个属性只在 `borderless="true"` 时生效，详见 [无边框窗口](/window/borderless#标题栏)。单独使用 `TitleBar` 组件时，对应属性名为 `layout` 和 `buttonStyle`。窗口文件中有任何错误时，不创建窗口。

## 相关页面

- [数据绑定与命令](/xml/data-binding)
- [自定义组件](/xml/custom-widget)
- [Schema 与离线校验](/xml/schema-tools)
- [C 语言使用 XML](/languages/c-xml)
