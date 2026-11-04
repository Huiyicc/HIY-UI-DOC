---
title: 资源、数据绑定与命令
---

# 资源、数据绑定与命令

`XmlContext` 保存 XML 界面用到的文字、样式、运行时数据、列表数据和事件处理函数。复制 `XmlContext` 共享同一份数据，重载布局后可以继续使用。

```cpp
XmlContext context;
context.setResource("title", "播放列表");
context.setBinding("volume", "50");
context.registerCommand("openSong", openSong, &state);
```

```xml
<VBox xmlns="urn:hiyui:ui">
  <Label text="{resource:title}"/>
  <Slider value="{binding:volume}" twoWay="value"/>
  <Button text="打开" onClick="openSong" commandParameter="track-01"/>
</VBox>
```

## 表达式

| 表达式 | 可用位置 | 值 |
|---|---|---|
| `{resource:name}` | 普通属性 | 资源中的文字，创建时读取一次 |
| `{binding:name}` | 可绑定属性、`commandParameter` | 运行时数据，变化时自动更新 |
| `{i18n:id\|原文}` | 可绑定的文字属性 | 当前语言的译文 |
| `{collection:name}` | `Repeater.items` | 列表数据 |
| `{item:field}` | `ItemTemplate` 内 | 当前列表项的字段 |
| `{item:index}` | `ItemTemplate` 内 | 当前项的序号，从 0 开始 |

文字属性中可以混合多个表达式：

```xml
<Label text="{resource:title} · 共 {binding:count} 项"/>
```

- 非文字属性只能写一个完整的表达式：`value="{binding:volume}"` 可以，`value="1{binding:volume}"` 不行。
- 需要字面花括号时写 `{{` 和 `}}`。
- 资源不存在时报错 `UnknownResource`。绑定不存在时报警告 `UnknownBinding`，之后用 `setBinding` 设置值即可生效。

## 资源

资源写在组件内，作为组件的直接子元素，必须有非空的 `id`：

```xml
<VBox xmlns="urn:hiyui:ui" gap="8">
  <String id="title" value="播放列表"/>
  <Style id="section" bg="Surface" radius="8" padH="12" padV="8">
    <State name="Hovered" bg="SurfaceVariant"/>
  </Style>

  <Label text="{resource:title}"/>
  <HBox style="section"><Label text="内容"/></HBox>
</VBox>
```

| 元素 | 用途 |
|---|---|
| `String` | 文字，`value` 为内容 |
| `Style` | 具名样式，组件用 `style="id"` 引用 |
| `ContextMenu` | 右键菜单，见 [菜单](#菜单资源) |

查找规则：

- 资源对所在组件的全部子组件可见，与声明顺序无关。
- 内层组件中的同名资源覆盖外层。
- XML 中找不到时，查找 `XmlContext` 中注册的资源。
- 同一层的资源 `id` 不能重复，不同类型也不行。

在 C++ 中注册全局资源：

```cpp
context.setResource("title", "设置");
context.setStyle("section", {.normal = {.radius = 8, .padH = 12, .padV = 8}});
```

### Style 属性

| 属性 | 取值 |
|---|---|
| `bg`、`color`、`borderColor`、`shadowColor`、`gradientFrom`、`gradientTo`、`backdropTint` | 颜色或主题角色 |
| `fontSize` | 大于 0 的整数 |
| `radius`、`padH`、`padV`、`marginH`、`marginV`、`borderWidth`、`shadowBlur` | 不小于 0 的整数 |
| `shadowOffsetX`、`shadowOffsetY` | 整数 |
| `lineHeight` | `0.5`–`4` |
| `opacity`、`shadowOpacity`、`gradientFromOpacity`、`gradientToOpacity`、`gradientMainStop`、`gradientGradStop`、`backdropOpacity`、`backdropTintOpacity` | `0`–`255` |
| `backdropBlurRadius` | `0`–`254` |
| `shadowTop`、`shadowRight`、`shadowBottom`、`shadowLeft` | 布尔值；都不写时四边都有阴影，写了任意一个时未写的边为 `false` |
| `shadowPlacement` | `Outer` 或 `Inset` |
| `gradientDir` | `None`、`Vertical`、`Horizontal` |
| `transition` | 过渡时长，毫秒 |

`State` 子元素设置其他状态的样式，`name` 为 `Hovered`、`Pressed`、`Focused`、`Checked` 或 `Disabled`。`State` 不支持 `backdrop` 开头的属性。

- 使用主题角色的颜色在切换主题时自动更新。
- 尺寸类属性在 DPI 变化时自动更新。
- 加载后再用 `bg()`、`style()` 等方法修改的字段，切换主题后保持修改后的值。
- `Style` 不写 `transition` 时，组件原有的过渡动画被清除。关闭主题动画时过渡立即完成。

## 运行时数据

```cpp
context.setBinding("volume", "50");
context.setBinding("count", "3");
```

```xml
<Slider value="{binding:volume}"/>
<Label text="音量 {binding:volume}，共 {binding:count} 项"/>
```

所有组件都支持绑定 `hidden`、`enabled`、`scrollable`、`opacity`、`flex`，其他属性是否可绑定由组件注册时决定。

| 方法 | 返回 | 说明 |
|---|---|---|
| `setBinding(name, value)` | `bool` | 设置值并更新所有绑定的组件 |
| `updateBinding(name, value)` | `XmlBindingUpdateResult` | 同上，返回详细结果 |
| `lastBindingUpdateResult()` | `XmlBindingUpdateResult` | 最近一次更新的结果 |

更新的执行方式：

1. 先检查所有绑定的组件能否接受新值，任一组件不接受时不做任何修改。
2. 检查通过后逐个应用。某个组件应用失败时结果为 `ApplyFailed`，已经更新的组件不会撤销。
3. `targetCount` 是参与更新的组件数，`updatedCount` 是成功更新的组件数。

更新过程中再次调用 `setBinding` 时，按调用顺序排队。组件销毁后自动解除绑定。

### 双向绑定

`twoWay` 写需要回写的属性名，用户操作组件时新值写回绑定：

```xml
<Slider value="{binding:volume}" twoWay="value"/>
```

- 目标属性必须是单个完整的 `{binding:...}`，组件必须支持读取该属性的值。
- 新值被其他绑定组件拒绝时，绑定保持旧值，组件恢复显示旧值。

## 多语言

```xml
<Label text="{i18n:app.title|设置}"/>
<Input placeholder="{i18n:app.search|搜索}"/>
```

调用 `setLocale()` 后文字自动更新。

- 表达式必须是整个属性的值，不能与其他文字或表达式混合。
- 不支持参数和复数，需要时在 C++ 中绑定文案。
- 不能用于 `twoWay`。

把 XML 文件或目录加入 `target_link_i18n(app SOURCES ...)` 后，构建时自动提取文案。见 [国际化](/core/i18n)。

## 列表数据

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

`Repeater` 的布局属性与 `VBox` 相同。`ItemTemplate` 内只能有一个根组件。

| 方法 | 说明 |
|---|---|
| `setCollection(name, items)` | 替换全部数据 |
| `appendCollectionItem` | 末尾追加 |
| `insertCollectionItem` | 在指定位置插入 |
| `replaceCollectionItem` | 替换指定位置 |
| `removeCollectionItem` | 删除指定位置 |
| `clearCollection` | 清空；不存在时创建空列表 |

- 字段名不能为空、不能重复，不能叫 `index`。
- 模板内的组件不能设置 `id`，不能嵌套 `Repeater`。
- `Repeater` 可以在 `ItemTemplate` 前声明资源，每一项都能使用。
- 列表数据未注册时，`Repeater` 先显示为空，并报警告 `UnknownBinding`。
- 每次更新先生成新内容，任一 `Repeater` 生成失败时，数据和界面都保持不变。结果中 `itemCount` 是更新后的项数，`updatedRepeaterCount` 是更新的 `Repeater` 数。

## 命令

`onClick`、`onPress`、`onLongPress`、`onChange` 的值是命令名：

```cpp
void openSong(const XmlCommandEvent &event, void *userData) {
  auto *state = static_cast<PlayerState *>(userData);
  if (event.value.kind == XmlValueKind::String)
    state->open(event.value.string);
}

XmlContextRegistration command = context.registerCommand("openSong", openSong, &state);
```

| `event.value` | 情况 |
|---|---|
| `String` | 设置了 `commandParameter` |
| 组件当前值 | 未设置 `commandParameter`，组件支持读取值 |
| `None` | 其他情况 |

`commandParameter` 可以包含表达式，`{binding:...}` 在事件触发时读取。

命令未注册时报警告 `UnknownHandler`，之后注册同名命令即可生效。注销后不再调用。

## 菜单资源

仅在 SDL 后端可用。`ContextMenu` 是资源，组件通过 `contextMenu` 属性引用：

```xml
<VBox xmlns="urn:hiyui:ui">
  <ContextMenu id="fileMenu" mode="Window">
    <Item text="打开" shortcut="Ctrl+O" onClick="onOpen"/>
    <Item separator="true"/>
    <Item text="退出" disabled="true"/>
  </ContextMenu>

  <MenuBar><Item text="文件" contextMenu="fileMenu"/></MenuBar>
  <Box contextMenu="fileMenu"/>
</VBox>
```

| `Item` 属性 | 说明 |
|---|---|
| `text` | 文字 |
| `shortcut` | 快捷键提示 |
| `iconCodepoint` | 图标 |
| `separator` | 分隔线 |
| `disabled` | 禁用 |
| `onClick` | 命令名 |

`Item` 可以嵌套形成子菜单。`mode` 为 `Inline` 或 `Window`。在 C++ 中用 `registerMenuResource` 注册的菜单也可以按名称引用。

## 相关页面

- [XML 布局快速上手](/xml/quick-start)
- [自定义 XML 组件](/xml/custom-widget)
- [国际化](/core/i18n)
